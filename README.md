# late-response-bugs

A text file that teaches coding agents to find a kind of web bug they otherwise walk straight past.

I built a whole tool for this first. Then I tested the tool against its own instructions, and the instructions won. So this repo is the instructions: [SKILL.md](SKILL.md).

![Bugs caught: 0% with only a browser, 22% with my tool, 34% with this text file](result.png)

## The bug

You search for one word, then for another. The first answer arrives last, and now the page shows results for a search you already replaced.

The same thing happens with tabs, filters, detail pages, the Back button and forms that load while you type. On a fast local server every answer arrives in order, so clicking through the app shows nothing wrong. To see the bug you have to hold one response back and deliver it late.

## Use it

The skill needs only [Playwright](https://playwright.dev), through Playwright MCP or plain test files. Run it on test apps with throwaway data, because the agent clicks real controls.

**Claude Code:**

```sh
mkdir -p ~/.claude/skills/late-response-bugs
curl -fsSL https://raw.githubusercontent.com/RamAddict/late-response-bugs/main/SKILL.md \
  -o ~/.claude/skills/late-response-bugs/SKILL.md
```

Then ask for something like "review this app for late-response bugs".

**Any other agent:** give it the file, or paste the text into the prompt. That is closest to how I tested it.

## What I did

### 1. Built a tool

Pocket Observer was an MCP server. It opened the app in Chrome, held network responses, delivered them in a chosen order and compared the final screens. When the order changed the result, it gave the agent both screens and a Playwright test that failed on the bug.

### 2. Tested it on small apps, where it started to look great

Each round compared agents with and without the tool. A bug counted only if the agent wrote a test that failed twice on the broken version and passed twice on the fixed one. The table shows how many runs caught the bug.

| Round | Apps with a bug | Browser only | Browser + tool | Browser + text |
|---|---|---|---|---|
| 1 | 5 small apps | 1 of 20 | 3 of 20 | not tested |
| 2 | 8 small apps | 6 of 48 | 38 of 48 | not tested |
| 3 | 8 small apps | 5 of 72 | 27 of 72 | not tested |
| 4 | 10 small apps | 15 of 120 | 66 of 120 | 55 of 120 |

The tool, the apps and the models changed between rounds, so compare within a row, not between rows. Round 1 was too small to show anything. Round 3 also had known bugs in Gitea and Grafana, a first hint that big apps were harder: 5 of 27 with the tool, 0 of 27 without.

Round 4 was the first time I gave some agents only the tool's written advice. The advice did most of the work. The tool's lead over it was small enough to be luck (p = 0.099), and it came entirely from one of the four models.

### 3. Tested it on real apps, where it lost

The last round used **21 real bugs in 13 big apps with public code**. Each bug had already been fixed by the app's own developers, and the agents got the version from before the fix. The task was a plain "review this web app release for user-visible bugs", with no mention of timing.

| | Browser only | Browser + tool | Browser + text |
|---|---|---|---|
| Claude Opus 5.6 | 0 of 21 | 14 of 42 | **19 of 42** |
| Claude Fable 5.2 | 0 of 21 | 8 of 42 | **12 of 42** |
| Claude Sonnet 5.6 | 0 of 21 | 6 of 42 | **12 of 42** |
| **All** | **0 of 63 (0%)** | **28 of 126 (22%)** | **43 of 126 (34%)** |

- **The text beat the tool** by 15 points when averaged over the apps (95% interval 4 to 26). All three models point the same way, but none of them shows it alone.
- **The tool was cheaper.** Its runs cost about 29% less than the runs with the text. I found no clear difference in time.
- **Agents did use the tool.** They called it in every run that had it.
- **The tool broke an app.** On WordPress it followed a "Deactivate" link, switched off the plugin that runs the site's database, and the site stayed down. It was never supposed to change anything.

### 4. Checked for false alarms

I also ran the agents on six versions where the known bug was fixed. They still reported timing bugs in 11 of 18 runs with the text, which looked bad at first.

Then each claim got its own repeatable test. All 24 findings from the text runs were real: those apps had other bugs of the same kind. The tool's runs made 12 findings; 9 were confirmed and 3, all the same fault, were disputed.

### 5. Stopped the tool and kept the text

The tool isn't published, because it can change data in the app you point it at.

## The 21 bugs

With only a browser, every one of these was missed in all 3 runs. The other two columns are out of 6 runs.

| Fix | What the user does | Tool | Text |
|---|---|---|---|
| [apache/superset#43306](https://github.com/apache/superset/pull/43306) | Search the charts for one word, then for another; the first answer comes last. | 6 | 6 |
| [kestra-io/kestra#18270](https://github.com/kestra-io/kestra/pull/18270) | Search the logs for one word, then for another; the first answer comes last. | 6 | 5 |
| [grafana/grafana#112606](https://github.com/grafana/grafana/pull/112606) | Search the library panels for one word, then for another; the first answer comes last. | 4 | 6 |
| [discourse/discourse#47532](https://github.com/discourse/discourse/pull/47532) | Search for one word and, before its results are there, for another; the results must be those of the last search. | 2 | 5 |
| [go-gitea/gitea#40289](https://github.com/go-gitea/gitea/pull/40289) | Preview a comment, go back and change the text, preview again; the first preview arrives last. | 1 | 4 |
| [home-assistant/frontend#55218](https://github.com/home-assistant/frontend/pull/55218) | Settings > Automations, filter by area. The answers about the first area arrive after the answers about both areas. | 1 | 4 |
| [home-assistant/frontend#54741](https://github.com/home-assistant/frontend/pull/54741) | Energy > Electricity: two days back, quickly. The answers for the first day arrive after those for the second. | 2 | 3 |
| [openobserve/openobserve#17389](https://github.com/openobserve/openobserve/pull/17389) | Search all folders, then go on typing before the first answer has arrived. | 1 | 4 |
| [home-assistant/frontend#53700](https://github.com/home-assistant/frontend/pull/53700) | History of two sensors; one is removed while the long-term figures of both are still on their way. | 3 | 1 |
| [payloadcms/payload#12026](https://github.com/payloadcms/payload/pull/12026) | In an order with three lines, add a line and remove the first one before the answer about the new line has arrived. | 2 | 1 |
| [payloadcms/payload#9180](https://github.com/payloadcms/payload/pull/9180) | Switch two columns, one after the other, before the first answer has arrived. The product remembers the choice, so they may start on or off. | 0 | 2 |
| [WordPress/gutenberg#86762](https://github.com/WordPress/gutenberg/pull/86762) | Type a link suggestion letter by letter; the answer for the shorter text comes last. | 0 | 1 |
| [PrefectHQ/prefect#21901](https://github.com/PrefectHQ/prefect/pull/21901) | Fill in a run by hand and leave the form open until the page has refreshed its data by itself. | 0 | 1 |
| [directus/directus#25660](https://github.com/directus/directus/pull/25660) | Save an order and go on to a new one while the first order's lines are still on their way; the empty form must stay empty. | 0 | 0 |
| [kestra-io/kestra#19708](https://github.com/kestra-io/kestra/pull/19708) | Watch a run to its end after opening its page directly; the first answer about its flow arrives after the run has finished. | 0 | 0 |
| [metabase/metabase#89448](https://github.com/metabase/metabase/pull/89448) | Group by one column, then quickly by another; the first answer comes last. | 0 | 0 |
| [openobserve/openobserve#17944](https://github.com/openobserve/openobserve/pull/17944) | Pick one folder, then another before the first one's dashboards have arrived. | 0 | 0 |
| [openobserve/openobserve#16547](https://github.com/openobserve/openobserve/pull/16547) | Import from an address, then from another one before the first has answered. | 0 | 0 |
| [apache/superset#45420](https://github.com/apache/superset/pull/45420) | Compare with one shift, then with another; the first answer comes last. | 0 | 0 |
| [twentyhq/twenty#33339](https://github.com/twentyhq/twenty/pull/33339) | Change a person's job title, then change it again; the answer to the first change comes last. | 0 | 0 |
| [twentyhq/twenty#27972](https://github.com/twentyhq/twenty/pull/27972) | Start a workflow and watch its run; an answer read while it was still going arrives after it has finished. | 0 | 0 |

The Home Assistant bug in the Energy view (#54741) is a doubtful case: on rare occasions its grading can fail for another reason. Without it the result is the same, 22% against 33%.

## What limits this result

- Only Claude models ran in the last round, at medium effort. I planned a GPT round and cancelled it after seeing the Claude results.
- The agents had the text in front of them from the start. As an installed skill, the agent has to decide to load it first.
- The false-alarm check was done by two Claude readers, not by people. One of them was the agent that ran the benchmark.
- In a few runs the agent's words suggest that it already knew the app or its fix. Leaving those out doesn't change the outcome.
- SKILL.md here is word for word the text used in the last round. In round 4 it was an earlier version.

## Next steps

The text still misses about two bugs out of three. Going through all 83 misses pointed to these changes. **None of them is in SKILL.md yet, and none has been tested.**

1. **Go deeper into the app.** Agents caught 36 of 60 bugs on the start page and only 7 of 66 further in. The text tells them to give the start page the largest share of the time. Try about a third, then open items, edit forms, menus and dialogs. Write one test per kind of fault instead of one per list.
2. **Add the missing situations:**
   - save, then go straight on to the next thing;
   - a page that updates itself, such as a running job;
   - two quick changes in the same form.
3. **Finish the proof.** Repeat anything seen once, make the test fail on a check and not on a time-out, and use the time that is left. Most missed runs stopped early.
4. **Hold more than GET.** The helper in the text only holds GET requests. In 9 of the 21 bugs the response to hold came from a POST or a WebSocket.

**How to test a new version:** old text against new text on bugs that aren't in the table above, since those are used up. I estimated 30 new bugs and 10 fixed versions, about 420 runs. That would usually show a gain of 16 points and would often miss a smaller one. Testing it as an installed skill, and on models other than Claude, would also be worth doing.

If you try one of these, open an issue or a pull request with what you found.

## License

[MIT](LICENSE)
