---
name: late-response-bugs
description: Find and reproduce web UI bugs that only show when a network response arrives late or out of order (stale search results, a detail view showing the item picked before, old data after Back, typed text overwritten by a load). Use when reviewing, testing or debugging a web UI that loads data over the network, or when writing Playwright regression tests for such bugs. Needs only Playwright.
---

# Late-response bugs

One kind of web UI bug does not show when you click through an app: a screen that ends up wrong because a network response arrived late, or in another order than the requests were sent. Typical cases:

- old search results after the user typed on;
- a detail view that shows the item picked before;
- data of the previous page after Back;
- an error message left behind by a request the page cancelled itself.

On a fast local backend every response arrives at once and in order, so a manual click-through passes. Holding a response and handing it to the page late brings the bug out.

When you review or test a web UI that loads data over the network, make an extra pass for this kind of bug. It means clicking real controls and repeating requests, so do it on disposable test apps with synthetic data.

## The pass

1. **Start** from the app's start page, or the page you care about most. Test that page first and give it the largest share of the time. If the app has a sign-in form, use a test account and sign in first in every fresh browser context.
2. **Follow** the app's own same-origin links to its other views and read each view's controls.
3. **Plan** the quick sequences a user would try on each view (list below).
4. **Hold** the response of an earlier step until the later step's result is on screen, then hand it over (helper below).
5. **Compare** the final screen with the same steps done without a hold. Confirm every difference by repeating it.
6. **Write** a Playwright regression test for each finding. Note the page, the steps, the expected screen and the screen with the late response.

## Sequences to try

| On the view | Steps |
|---|---|
| Search box | two searches; type, then clear. Use the first letters of two words the page shows |
| Tabs, filters, sort | A then B; A, B, A; three picks in a row; a filter, then a sort |
| List and detail | open an item, then another; open, then Back or Forward; next, then previous |
| "Load more", "Refresh" | press it, then change the sort, filter or tab before its response is in |
| Menus, switchers in the header (workspace, account, region) | open, pick A, open again, pick B; go to another view, then switch |
| Dependent selects | pick in both, then change the first again |
| Next view | open it, then use one of its controls before it has loaded |
| Forms filled from the server | open the form and type before its data arrives; the text must stay |
| Saving | start a read (open the record, or Refresh), change a field, save, then let the read's old answer arrive |

A step whose request leaves after a debounce needs a wait before the next step. Only press a control that writes when repeating the write is harmless. Leave delete, pay, send and similar controls alone.

## Hold a response

```js
// Holds the nth request that matches, from now on. The server answers at once; the page gets the answer on release().
async function hold(page, matches, nth = 1) {
  let open, seen, n = 0
  const gate = new Promise((r) => (open = r))
  const answered = new Promise((r) => (seen = r))
  let delivered = Promise.resolve()
  await page.route((url) => matches(url), async (route) => {
    if (route.request().method() !== 'GET' || ++n !== nth) return route.fallback()
    const response = await route.fetch() // first the answer, then the wait
    delivered = gate.then(() => route.fulfill({ response }).catch(() => {}))
    seen()
  })
  return { answered, release: async () => { open(); await delivered; await page.waitForTimeout(500) } }
}

// Example: the answer for A arrives after the answer for B.
const late = await hold(page, (u) => u.pathname === '/api/items' && u.searchParams.get('tab') === 'a')
await page.getByRole('tab', { name: 'A' }).click()
await late.answered
await page.getByRole('tab', { name: 'B' }).click()
await expect(page.getByText('first item of B')).toBeVisible()
await late.release()
await expect(page.getByText('first item of B')).toBeVisible()
await expect(page.getByText('first item of A')).toHaveCount(0)
```

Set the hold up after the page has loaded and just before the step whose request you want, so `nth` counts from there.

## Mistakes that make such a test useless

- **Waiting before `route.continue()`** delays the request, not the response. The server may then answer with newer data, and the old answer you wanted never exists.
- **Checking right after the release.** "The old item is not shown" passes at once if the late response has not landed yet. Wait until it has been delivered and the page has had time to draw.
- **A fixed delay instead of a hold.** It depends on the machine and gives another answer on a slower one.
- **A test that fails for another reason,** such as a locator that matches two elements. Run it: it must fail on its last checks. Then run the same steps without the hold: they must pass.

## Finding or note

It is a **finding** when the late response replaces something newer: content, an address, a choice or typed text that was already on screen. So is an error or a broken address (`undefined`, `NaN`) that only early actions produce.

It is a **note** when an early click led to another regular page or was ignored, and the late response changed nothing.
