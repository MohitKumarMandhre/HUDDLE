# Huddle

**Every AI agent you run, in one glance. Every question, one click away.**

> Showcase copy of [Huddle's live Agency README](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/README.md).
> This folder contains only the README and its images. Installation and updates still come from the Agency plugin.

Huddle is a small always-on-top Windows overlay. It lists every active Copilot agent session on your PC, whether it runs in
**VS Code**, **Agency**, a **terminal** or the **GitHub Copilot app**, shows what each one is doing, and lets you answer its
questions without opening the window it runs in. **This plugin is the whole of Huddle: say "install huddle" in an Agency session and
it is on your screen in about 30 seconds, and every later version arrives the same way, from this folder of the playground.**

![Huddle's pane in light and dark mode. A question about which pipeline template to extend is open, with its options and a box to type in. Below it two sessions show a progress bar, at 50 and 40 per cent, one has failed and one has completed. The header counts three sessions that need input.](docs/img/hero.png)

**Contents:** [The answer in 30 seconds](#the-answer-in-30-seconds) &middot; [1 Problem](#1-the-problem) &middot;
[2 Solution](#2-the-solution) (what a session shows: [progress, activity and subagents](#what-each-session-tells-you), and
[where it works](#where-it-works)) &middot; [3 Value](#3-the-value) &middot; [4 Install](#4-install-in-four-steps) &middot;
[5 Trust](#5-trust-and-security) &middot; [6 Glossary](#6-glossary)

## The answer in 30 seconds

| | |
|---|---|
| **The problem** | Engineers now run several AI agents at once. When one stops to ask a question it waits, silently, for a person who may be looking at something else, and if its window is minimised nobody knows. Time is lost twice: the agent idles, and the person later hunts for the right tab. |
| **The solution** | Huddle lists every live Copilot session, shows what each one is doing, and when one needs you it shows the real question and lets you answer in place. |
| **Why it is safe to try** | It reads files Copilot already writes. There is no server, no account and no telemetry, and the running app makes no network connection. It installs for one user in about 30 seconds, with no administrator rights. |
| **The proof** | 4 session surfaces in one view, 4 ways to answer in place, 1,132 unit tests and 449 end-to-end checks that drive the real window (Huddle 0.17.0). |
| **How to get it** | One command, then one sentence: [Install in four steps](#4-install-in-four-steps). Nothing to get access to: the plugin carries Huddle, and every update comes through it. |

## 1. The problem

**Agents stall silently, and people lose time finding out.**

Several agents now run in parallel across VS Code, terminals, Agency and the GitHub Copilot app. Each surface has its own window, its
own tabs and its own idea of a notification. An agent that needs a decision stops and waits; if its window is minimised or buried,
nobody knows. The founding brief was one sentence: *when I minimise VS Code or Agency, I have no idea what my agents are doing.*

| | Pain point | What it looks like |
|---|---|---|
| **P1** | No shared picture | State is visible only where a session runs, and only while that window is in view. Four surfaces mean four places to look. |
| **P2** | Silent blocking | A question or a permission request makes no signal outside its host window. Windows toasts are easy to miss and cannot carry an answer. |
| **P3** | Context-switch tax | Answering one line means finding the window, switching, answering and switching back. The interruption costs more than the answer. |
| **P4** | Late failure discovery | A failed run is found when you come back, after the wall-clock time is already gone. |
| **P5** | Fragmented trust | Tools that bridge surfaces tend to need a service, a token or telemetry, which many organisations will not grant for a convenience. |

The same three tasks, with and without Huddle:

![Two timelines of the same three agent tasks on one scale from 0 to 120 minutes. Today, Agents A, B and C wait 37, 8 and 55 minutes for someone to notice that they asked something, shown as hatched orange bars labelled "waiting to be noticed", and the last of them is done at 115 minutes. With Huddle the hatched waits shrink to 3, 2 and 4 minutes and all three are done at 72 minutes, a green band marks the 43 minutes sooner, and the waiting for a person falls from 100 minutes to 9. Each agent is one of Huddle's own characters: it concentrates while it works, opens its eyes wide with an orange exclamation mark when it needs a person, and smiles when it is done.](docs/img/waiting-time.png)

All three finish at 115 minutes today and at 72 with Huddle. This is an illustrative model, not measured data: only the waiting for
a person differs. Copilot's own session logs stamp when each question starts and when it is answered, so the real numbers can be
measured without new tooling.

## 2. The solution

**One glance shows every agent; one click unblocks it.**

Huddle sits in the top-right corner of your screen, always on top. It finds every active session on the PC by reading the files
Copilot already writes, shows the exact question or failure, and answers where the question was asked.

| Pain point | What Huddle does about it |
|---|---|
| **P1** No shared picture | One list of every live session, with where it runs, its state and its plan progress. Tabs filter by VS Code, Agency, Terminal and Copilot app. |
| **P2** Silent blocking | The bar and the pane buzz and glow orange every two seconds until you answer. No toasts, no flashing taskbar. The pending question is shown in full on the card. |
| **P3** Context-switch tax | Type, pick an option or press **Continue** on the card, and Huddle checks the target and confirms from the session's own log. Or open the exact VS Code tab, Windows Terminal tab or Copilot app window in one click. |
| **P4** Late failure discovery | A failed session turns red at once, with a counter on the bar and a gentler cue. |
| **P5** Fragmented trust | Local only: no server, no account, no telemetry, no credentials held. It never approves a permission for a session it did not start. |

### Everything it does

| | |
|---|---|
| **Finds every active session** | Sessions appear and disappear on their own. Each card names the session and where it runs. |
| **Shows what needs you** | The pending question or approval is shown on the card, a long one cut off after six lines with **Show more** to open the rest (a question keeps up to 2,000 characters, and its page shows them all). Sessions that need input or failed are tinted and edged in vivid orange or red. |
| **Answers in place** | A question that takes one answer (a number, a few words, a choice or **Continue**) is answered in the pane, whether the session runs in a terminal, Agency, VS Code or the GitHub Copilot app. Huddle checks the target first and confirms from the session's own log. |
| **Gets your attention without notifications** | There are no toasts and no taskbar flash. While a session needs input, the bar and the pane buzz and glow every two seconds until you answer. |
| **Takes you to the running session** | Opens the exact VS Code tab, selects the Windows Terminal tab, or raises the Copilot app window. |
| **Shows progress** | A bar across the top of every card, with a segment for each task of the agent's plan, its percentage and the task being worked on. |
| **Shows what it was asked and what it did** | A session's page keeps your latest prompt and its tasks in view, with the agent's recent steps one click away. |
| **Opens subagents** | When an agent hands work to subagents, they are listed on its page. Click one for its own page: the prompt it was given, its steps and its state. |
| **Shows the whole run** | The green **Agent trail** button on a session's page opens a scrollable window for that one session: its tasks as a graph from where it started to what is running now, and every call and step it took, in order, each with the command it ran or the file it touched. The Windows taskbar stays in view. |
| **Gets out of the way** | Fold it into a draggable bar with three counters: results ready (green), needs input (orange), failed (red). **Ctrl+Shift+H** brings it back from any program. |
| **Fits the way you work** | **Expand** opens the pane to 640 pixels so that long questions and options read on fewer lines; drag its edges or lower corners for any size from 320 by 240 up to your screen, and Huddle remembers it. |
| **Light or dark** | Follows Windows, or choose. |

A question and a permission request, as they appear on a card (the first takes a number, the second is answered with one click). The
permission card is a sample of a session that Huddle started itself, the only kind it offers **Allow once** and **Deny** for:

![Two cards from the pane. One asks "What number would you like me to square?" and has a box for the number and a Send button. The other asks for approval to run "npm test -- checkout" and offers Allow once and Deny.](docs/img/cards.png)

Sessions that Huddle starts itself (**New session**, source builds only: the installed Huddle does not carry the Copilot SDK) can be
approved, answered and sent messages from the pane. For sessions that run elsewhere, which is every session an installed Huddle
shows, it answers their questions but never approves a permission: the card shows the request in full with a button to the app that
asked, and the pane takes you there.

### What each session tells you

**Progress sits on top of every card.** If a session keeps a task list, its card opens with a bar: a segment for each task (green
done, blue in progress, red blocked, grey still to do), the percentage and the task being worked on. You see how far each agent has
got without opening anything. A session with no task list shows no bar rather than a made-up one, and only the latest prompt's tasks
count, so old work never reads "12 of 12".

![Two session cards with a progress bar across the top of each. Upgrade the logging library is 40% done: two of five tasks are complete and Update the logger calls is in progress. Draft release notes is 50% done.](docs/img/card-progress.png)

**Click a card for the whole story.** Below the progress bar and the status chips, the page's **Latest activity** answers "what did I
ask, and where is it?":

- **Latest prompt.** The last thing you asked, with a chip that says where it stands: **Active** while the agent works on it, then
  **Completed**, **Failed** or **Closed**, or **Needs input** when it is waiting for you. A long prompt folds behind **Show more**.
- **Tasks.** The agent's task list for that prompt, each task with its state and a count such as "2 of 5 completed". When the latest
  prompt has made no list, the newest earlier one is shown as *Earlier tasks* and says so.
- **Recent activity.** The latest ten steps the agent took, each with the tool it used and how it ended.

**Subagents are shown, and you can go in.** When an agent hands work to subagents (an explore, task or code-review agent, for
example), its page gets a **Subagents** section with a row for each one, running or finished, and its status. Click a row for the
deep dive: that subagent's own page, with the prompt it was given, the steps it has taken and its state, kept up to date live.
Subagents are read from the session's own log, so they appear as they start and change as they finish or fail. They are listed on
their parent's page and not in the pane, **Back** returns to the list, and they go away with their parent.

![The page of a subagent, the Task agent, which is in progress. It shows the prompt the agent was given, to move the logger calls to version 4 and run their tests, and its recent steps: two edits that are done and a test run in progress. A green Agent trail button below the button to the app opens the subagent's own trail.](docs/img/subagent-page.png)

**The agent trail shows the whole run.** The green **Agent trail** button on a session's page (a subagent's too) opens a window of its own
for that one session. It fills the work area of your display like any other maximized window, so the Windows taskbar stays in view, and
it has its own button on the taskbar. It scrolls, and **Esc** or **Close** leaves it. While it is in front, the pane steps aside; put
the trail on the taskbar and the pane comes back, so you keep seeing your agents. It has two parts:

- **Tasks.** The plan as a graph, left to right: a node for where the session started, with the prompt that began the work, then each
  task after the tasks it waits for, with a line between them. The dependencies are the agent's own (the `todo_deps` table of its
  `session.db`); a plan that names none is one column. Each task says whether it is completed, in progress, not started or blocked,
  and when it began and ended when Huddle knows that. What is running now is highlighted. **Click a task** and what happened while it
  ran is listed right below it: every call and reply from the moment it began to the moment it ended, each with how it ended. A task
  whose beginning Huddle cannot tell says so instead of guessing which calls were its. Once a session is finished the graph does not
  go empty: if its agent cleared the list, the last list stays (under *Earlier tasks*); if it never kept one, the graph shows the last
  five things the session did as a chain from the start (*Last actions*), each with how it ended, and a click lists the call.
- **Calls and activity.** Everything the session did, oldest first: your prompts, every call with how it ended (a failed one says
  what went wrong, a running one for how long), the agent's replies, and the calls of its subagents, each named. A band marks where
  each task began and ended, so the calls between two bands belong to that task. **Latest** takes you to the newest step, and the
  page keeps it in view while you are reading it.

The trail of the sample session Upgrade the logging library, which is in progress. Its plan is a graph from where it started: two
tasks are done, one is running and two wait for it. Below the graph are the calls it made, in order, with its subagents' calls named:

![The agent trail window of Upgrade the logging library, a session in progress. Tasks, 2 of 5 completed, is a graph joined by lines: a Start node with the prompt, two completed tasks, the task in progress highlighted, and two tasks that have not started. Below it, Calls and activity lists the prompt, the plan, a band where the first task started and the calls of the Explore agent subagent, with a Latest button at the bottom right.](docs/img/trail-overview.png)

Every call says what it did, not only that it did something. Under its headline, in small monospace type, is the command that was
run and where, the whole path of the file or notebook that was read, created or edited, what was searched for and where, the address
that was fetched, or what was passed to a tool. A long text is cut off after three lines, and **Show more** opens the rest. A path is
one line: when the line is too short for it, its middle is left out so that the folder and the file stay in view, and the whole path is
its tooltip. Where the agent describes a command in its own words, that is the headline (*Build the bundle*, not *Running command*).

A click on a task opens its list. Here the completed task Find every call to the old logger lists the prompt that a subagent was
given and two searches, each with its pattern and its folder:

![The agent trail of Upgrade the logging library with one task opened. A click on the completed task Find every call to the old logger lists what happened while it ran: the prompt that the Explore agent was given, a search of src with its pattern and folder in monospace type, and the same search made by the Explore agent. The other tasks are closed.](docs/img/trail-activity.png)

A session that is at work with no task list shows its calls and says so; a finished one keeps its last tasks, or its last actions when it
never had a list. Huddle keeps the latest 500 steps of a session, and the page says when older
ones were dropped. The trail is drawn from what Huddle already holds for the session, in the same kind of sandbox as the pane; it
reads no other file.

A finished session that kept no task list shows its last actions as a chain from the start. This one made four calls and one of them
failed; a click on it shows what it said:

![The agent trail of Review API changes, a finished session with no task list. Last actions shows its four last calls as a chain from Start. Reading docs\migration.md failed and is opened: it lists the call, the tool and the time, and in red File not found: C:\work\sdk\docs\migration.md. The other three actions completed.](docs/img/trail-last-actions.png)

Every part of a session's page is numbered in the [glossary](#screens-what-you-are-looking-at).

### Where it works

**One list for four places.** Huddle follows Copilot wherever it runs, all at once, and the tabs under the title filter the list by
place. Every session gets the same card: its name, where it runs, its state, its progress and its question. Only two things differ:
how an answer reaches the session, and where the arrow takes you.

| Where | How Huddle finds it | How an answer gets there | What the arrow or **Open in …** does |
|---|---|---|---|
| **VS Code**: Chat, and Copilot CLI sessions that VS Code runs | VS Code's chat storage and Copilot's session files, matched to the window that owns them | Through VS Code itself: its agent host for the CLI sessions it runs (nothing to install), the **Huddle Companion** extension for chats, or typed into the integrated terminal | **Open in VS Code** raises the window; with the companion it opens the exact chat or terminal tab |
| **Agency** | Agency starts the Copilot CLI, so Huddle finds it by its process and reads its session files | Typed into the session's terminal, after Huddle checks that the question is on that terminal's screen | **Go to Agency session** raises the terminal window and selects the session's tab |
| **GitHub Copilot CLI** in a terminal: Windows Terminal, a console window or PowerShell | The same: a Copilot process that runs under a shell | The same: typed into its terminal after the check | **Go to Terminal session** raises the terminal and selects the tab |
| **GitHub Copilot app** | The app's own session files and the app's process | UI Automation presses the app's own answer buttons or fills its box, without bringing the app forward | **Open in GitHub Copilot app** raises its window; pick the session in its list |

![The pane's tabs, All 7, VS Code 3, Agency 2, Terminal 1 and Copilot app 1, above one card from each place: Draft release notes in VS Code, Migrate pipeline YAML in Agency, Review API changes in a terminal and Upgrade the logging library in the GitHub Copilot app.](docs/img/surfaces.png)

The picture is drawn wider than the pane so that all five tabs show at once; in the pane the strip scrolls sideways. [Answer route](#terms-how-it-works)
in the glossary and chapter 3 of the [engineering reference](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/docs/engineering.md) say how each route works and what it checks first.

### How it works

```mermaid
flowchart LR
    S["Your sessions<br/>VS Code, Agency,<br/>terminal, Copilot app"] -->|"write session files and logs"| F[("Files on your PC")]
    F -->|"read only"| H["Huddle"]
    H --> U["Pane and bar<br/>state, plan, question"]
    U -->|"you answer"| V{"Target<br/>verified?"}
    V -->|"yes: console keys, agent host,<br/>companion or UI Automation"| S
    V -->|"no: nothing is sent"| U
    S -->|"the session's own log<br/>confirms the answer"| F
```

### The bar

Folded into the bar, Huddle shows a buddy for every session, the question that needs you, three counters (ready, needs input,
failed) and an arrow that takes you to the session:

![Huddle's compact bar in light mode with a session that needs input. Three small characters stand for the sessions, the question "What number would you like me to square?" is shown, and the counters read one ready, three need input and one failed.](docs/img/bar-attention-light.png)

## 3. The value

**Huddle does not make agents smarter. It removes the wait between an agent asking and a person answering.**

| Lever | What changes | How we would know |
|---|---|---|
| **Agent time recovered** | Shorter gaps between a question and its answer put agent hours back to work, so batches of work finish sooner. | Minutes an agent waits, per question. |
| **Engineer focus recovered** | One click replaces find, switch, answer and switch back: fewer and shorter interruptions. | Seconds and clicks per answer. |
| **Risk reduced** | Failures are seen in seconds, answers reach verified targets, and the tool holds no credentials. | Time to notice a failure; wrong-target answers (the target is zero). |

**The number to test.** On the illustrative model in the [solution brief](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/docs/overview.html)
(40 engineers, 220 working days, a quarter of a maintainer's time to run Huddle), it repays its running cost if it saves each
engineer about **three minutes a working day**. Less than that and it does not pay back; more is margin. Every input there is an
assumption until a trial replaces it with a measurement.

## 4. Install in four steps

**About two minutes, no administrator rights.** You add Huddle's plugin from Agency's marketplace; the plugin carries Huddle and
installs or updates it whenever you ask in plain English.

You need:

- Windows 10 or 11 (x64) and the Agency CLI (`agency --version` prints a version). The plugin is for Windows and for the Copilot
  engine.
- A Microsoft-managed GitHub account that can read the playground (`agency-microsoft/playground` is an internal repository, so yours
  can), which is how Agency fetches any plugin of the marketplace.
- About 1 GB of free disk while it installs: Huddle takes about 360 MB, and the 144 MB runtime it runs on is kept for updates.

**1. Add the plugin from Agency's marketplace.** Once per PC:

```shell
agency plugin install market:huddle@playground --engine copilot --cache-policy auto --cache-ttl 3600
```

`--engine copilot` matters: without it Agency also tries Claude and reports an error, although the Copilot install worked.
`--cache-policy auto --cache-ttl 3600` keeps the plugin fresh: Agency refreshes it in the background when it is more than an hour
old, so a newer Huddle is in it by the time you ask for it.

**2. Check that it is there.**

```shell
agency plugin list
```

`huddle` should be in the list, for example `huddle — market:huddle@agency-microsoft/playground (version: 1.3.0, ... engines: Copilot)`.

**3. Start a new session with Agency.**

```shell
agency copilot
```

Use `agency copilot` (or `agency cp`): a plain `copilot` does not load plugins that Agency installed. To try the plugin for one
session without installing it, start with `agency copilot --plugin market:huddle@playground`.

**4. Say it.**

> install huddle

The first time, Copilot asks you to approve running the plugin's install script; say yes. It checks the files of Huddle that the
plugin carries, downloads the Electron runtime that Huddle runs on (144 MB, once, from Electron's own releases), checks that
against a SHA-256 the plugin pins, puts Huddle on it for you alone and starts it, in about 30 seconds. A small bar appears at the top
right of your screen. Press **Ctrl+Shift+H** to open the pane.

![A terminal that shows what the install script prints: it downloads the Electron 43.8.8 runtime, unpacks Huddle 0.15.0 into the Programs folder of your profile and reports what is new.](docs/img/terminal-install.png)

**What to expect.** When an agent needs you, the bar turns orange and buzzes every two seconds. Press **Ctrl+Shift+H**, type or
pick the answer on its card and press **Send**; the card clears when the session carries on. Nothing is sent until you do.

What happens when you say it:

```mermaid
sequenceDiagram
    actor You
    participant A as agency copilot
    participant K as Huddle skill
    participant I as install.ps1
    participant P as The plugin's payload
    participant E as Electron releases
    You->>A: install huddle
    A->>K: the request matches the skill
    K->>I: run the script (you approve it the first time)
    I->>P: read payload.json and check every file's SHA-256
    I->>E: download the Electron runtime, once, over https
    E-->>I: electron-v43.8.8-win32-x64.zip
    I->>I: check its size and SHA-256 against the pin, refuse a mismatch
    I->>I: unpack, draw the icon, put Huddle on the runtime, pack the VS Code companion
    I->>I: swap it in for you alone, then start Huddle
    I-->>You: a bar at the top right, and Ctrl+Shift+H opens the pane
```

### Other ways to install the same plugin

```shell
# Agency: try the plugin for one session, without installing it
agency copilot --plugin market:huddle@playground

# Copilot CLI, without Agency (it also lets Copilot offer updates of the plugin)
copilot plugin marketplace add agency-microsoft/playground
copilot plugin install huddle@agency-playground
```

A plugin is loaded only by the tool it was installed with: `agency copilot` (or `agency cp`) for one installed with Agency, `copilot`
for one installed with Copilot CLI. Agency installs a plugin of one name from one place only: to move to another command, run
`agency plugin uninstall huddle` first.

### Use it: what to say

| Say | What happens |
|---|---|
| install huddle / update huddle | Refreshes the plugin, then installs Huddle, or updates it when the plugin carries a newer version. Nothing when it is current. |
| is there a new huddle? | Says which version is installed and which the plugin carries, and what is new. |
| start huddle / open huddle | Starts it, or brings its pane up. |
| install huddle again | Puts the same version on again, for example after something was damaged. |
| uninstall huddle | Removes the program and the kept runtime. Settings stay unless you ask for them to go. |

The same script runs without Copilot. From the plugin's own folder (where `skills\huddle\install.ps1` is), run
`powershell -NoProfile -ExecutionPolicy Bypass -File skills\huddle\install.ps1 -Check`; `Get-Help .\skills\huddle\install.ps1 -Detailed`
lists every option.

### How a new version reaches you

Huddle never updates itself, and nothing is installed without your say. The plugin is how a new Huddle arrives:

1. **It is merged here.** A new version goes into this folder of the playground by a reviewed pull request. The plugin's version and
   Huddle's go up together, and Agency lists the new plugin within minutes.
2. **Your copy of the plugin refreshes.** With `--cache-policy auto` Agency refreshes it in the background when it is more than an
   hour old, and it prints a notice when newer content exists. To do it by hand, run the install command again with `--refresh`
   (Copilot CLI: `copilot plugin update huddle`).
3. **You say it.** *Update huddle* refreshes the plugin if it can, says what is installed and what is new, and updates. The runtime is
   not downloaded again unless Electron's version changed, so an update downloads nothing and takes about fifteen seconds, most of it unpacking. *Is there a new huddle?* only tells you.

![A terminal that shows the check and the update: the check reports that Huddle 0.14.0 is installed and 0.15.0 comes with the plugin, and the update replaces it, using the runtime that was downloaded before.](docs/img/terminal-update.png)

To go back after a version was withdrawn, the owner publishes the older code as a new, higher version; the install script keeps an
install that is newer than the plugin unless it is run with `-AllowOlder`.

### If something goes wrong

| Symptom | What to do |
|---|---|
| Agency installs the plugin but then reports an error for Claude | Add `--engine copilot` to the install command. The Copilot install worked; the error is Agency also trying Claude. |
| Saying "install huddle" does nothing | A plugin installed with Agency is loaded only by sessions that Agency starts (`agency copilot` or `agency cp`), and only by a session started after the install. Start a new one. |
| *Could not download the Electron runtime* | This PC cannot reach github.com (a proxy, a firewall or no network). Download the file whose address the message gives by other means, and run again with `-ElectronZip <that file>`: the script checks it against the pinned SHA-256, so a wrong file is refused. |
| *does not match the size and SHA-256 that this plugin pins*, or *is not the file that payload.json describes* | The file that arrived is not the one that was published, and nothing was installed. For the runtime, delete `%LOCALAPPDATA%\Huddle\cache` and run again. For a file of the plugin, refresh the plugin (run the install command again with `--refresh`). If it repeats, tell the owner. |
| *There is not enough room* | Huddle needs about 1 GB free while it installs: its own 360 MB, the old copy beside it for the swap, and the download kept for updates. |
| *still running* | Huddle did not quit when asked (it may be asking whether to end agents it started). Quit it from its icon, then run again; add `-Force` only if you do not mind it being ended. |
| *Huddle was started but is not running* | Only one copy of Huddle runs per PC, so a second start hands over to the first and ends. This is usual when a copy built from source is running: quit it from its icon, then say *start huddle*. |
| Windows blocks `Huddle.exe` | Your organisation only allows signed programs, and Huddle's is not signed. Ask whoever manages that policy to allow it. |
| Task Manager calls it *Electron* | Huddle runs on the standard Electron runtime, which names itself that on the Processes tab. The Details tab shows `Huddle.exe`. |
| Ctrl+Shift+H does nothing | Huddle is not running (say *start huddle*), or another program holds those keys. **⋯**, **Change shortcut…** chooses others. |

### What the install script does, and what it does not

- It reads the payload that the plugin carries (`payload/payload.json`) and checks every file against its size and SHA-256 before it
  copies anything. Text is compared with LF line endings, so a Windows checkout that changed them does not matter.
- The only thing it downloads is the Electron runtime: one file, from `github.com/electron/electron`, over https with every redirect
  checked to be https. It is used only when its size and SHA-256 are the ones the payload pins; it is kept in
  `%LOCALAPPDATA%\Huddle\cache`; and `-ElectronZip` takes a copy you fetched yourself.
- It installs for the current user, in `%LOCALAPPDATA%\Programs\Huddle`, with no administrator rights, and only one run at a time
  works on a folder. The downloaded runtime, which every install of yours shares, has a lock of its own, so two installs in
  different folders cannot disturb each other's download.
- It asks a running Huddle to quit the way its own menu does, and ends nothing unless told to (`-Force`). It never takes an install
  that is newer than the plugin back to an older one unless told to (`-AllowOlder`).
- It sends your Windows sign-in to no one but the proxy that Windows is set to use, as a browser does.
- It restores or deletes a `Huddle.old` or `Huddle.new` beside the install only when that is Huddle's, and leaves any other
  folder alone; a folder that is or holds a link (a junction or a symbolic link) is never replaced or removed.
- The one downloaded program it runs is the Electron runtime it has just checked: to draw Huddle's icon in a window that is never
  shown, and to start Huddle. It has no `Invoke-Expression`, never changes the execution policy or Windows Defender, and fetches
  nothing from a repository of ours.

The details are in [security.md](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/docs/security.md) (*The install script*). What the checksums prove is that what is installed is what
was reviewed into this folder, and that the runtime is the release Electron published; the trust in the people who may change this
folder is the playground's review (see [5. Trust and security](#5-trust-and-security)).

### Remove

Say *uninstall huddle* (its settings stay unless you ask for them to go), then run `agency plugin uninstall huddle` to remove the
plugin. Without the plugin, run `%LOCALAPPDATA%\Programs\Huddle\install.ps1 -Uninstall`: the copy of the script that is kept in the
install folder can start and remove Huddle on its own.

### Where Huddle comes from

From this folder. `payload/` holds Huddle's own files, readable and not minified: the bundled app (each module is marked by a
comment with its path), the VS Code companion unpacked, the program that draws the icon, and `payload.json`, which lists every file
with its SHA-256 and names the Electron runtime to put them on. Nothing is downloaded from a repository of ours, so there is no
repository to get access to; the app is built from the owners' source, and a new version reaches you only
by a pull request into this folder.

## 5. Trust and security

**Huddle holds no credentials. Identity is the Windows user, and every action needs an explicit click on a verified target.**

| Security control | What it guarantees |
|---|---|
| **Local only** | No server, no account, no telemetry. The page's Content Security Policy forbids network access (`connect-src 'none'`), and the only connections the app opens are to local named pipes. |
| **Read only** | Session files are read and never changed. A session's `session.db` is opened read-only. |
| **Sandboxed window** | Sandbox, context isolation, no Node access, and 29 allow-listed channels. The app accepts messages only from its own page. |
| **Explicit action** | Nothing is sent until you press **Send**, pick a choice or press **Continue**. |
| **Verified target, fail closed** | Huddle checks the target before it acts and counts an answer as delivered only when the session's own log says so. If a check cannot be passed it does nothing and says why. |
| **Bounded answers** | Text up to 2,000 characters. Ctrl+C and Ctrl+D are refused. A form with several fields, or with more than 12 options, is never answered here. |
| **No approvals by proxy** | A permission is never approved for a session Huddle did not start. |
| **Reviewed supply chain** | Huddle reaches you only through this folder: a pull request needs a reviewer who is not its author, and the playground's security scan, shell-safety check and governance checks run on it. The files are readable, each has a SHA-256 in `payload.json`, and the install script refuses any that differs. |
| **A pinned runtime** | The one download, Electron's runtime, is accepted only when its SHA-256 equals the one pinned in the reviewed `payload.json`. Electron 43.8.8 includes the fix for the 2026 certificate advisory (GHSA-jr5w-w6x2-84p9). |
| **Safe installer** | HTTPS only, one run at a time per folder, only Huddle's own folders touched, no `Invoke-Expression`. |
| **Small companion** | The VS Code extension listens on a local named pipe, demands a random 128-bit token and accepts four short requests. |

[security.md](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/docs/security.md) lists every control and says how to report a problem. Chapter 6 of the
[solution brief](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/docs/overview.html) draws the authentication and authorization flows.

## 6. Glossary

How Huddle works in plain words: the terms and the security control behind each, the screens, the shortcuts and the success criteria.

### Terms: how it works

| Term | What it is and how it works | Control that keeps it safe |
|---|---|---|
| **Session** | One Copilot conversation: a chat in VS Code, a run in a terminal or Agency, or a task in the GitHub Copilot app. Huddle finds sessions by reading the session files Copilot writes under your profile, the process list and VS Code's chat storage, and keeps the list current on its own. | Read only. A session's `session.db` is opened read-only; IDE lock files are read only for the process id, folders and IDE name. |
| **Surface** | Where a session runs: VS Code, Agency, a terminal or the GitHub Copilot app. Each card names it, and the tabs under the title filter by it, with counts. | A label only. |
| **Pane, bar and buddy** | The two shapes of the window. The **pane** lists sessions. **–** folds it into the draggable **bar**, which shows a **buddy** (a small character whose face follows the session's state) for each session, the question that needs you and three counters. **Ctrl+Shift+H** brings the pane back. | The page is sandboxed, with context isolation, no Node access and a strict Content Security Policy. It reaches the app only through 29 allow-listed channels. |
| **Card and status** | One session in the pane: its name, where it runs, what it is doing, its age and a coloured status: **Completed** (green), **In progress** (blue), **Needs input** (orange), **Failed** (red) or **Idle** (grey). The bin icon on a session's page hides it; **⋯, Refresh and show hidden** brings hidden sessions back. | Agent text is always shown as text. Hiding a session Huddle did not start never stops it. |
| **Attention cue** | How Huddle gets your attention without notifications. While a session needs input, the bar and the pane buzz and glow orange every two seconds until you answer; a failure turns them red, more gently. There are no toasts and the taskbar does not flash. **⋯, Animation, Off** stills it. | The pane holds still while the answer box has the keyboard, the bar holds still while the pointer is over it, and a minimised window comes back without taking the keyboard. |
| **Question** (`ask_user`) | Copilot's tool for an agent to ask you something. Huddle shows the control that fits: a number box, a text box, a button for each option (up to 12), **Yes** and **No**, or **Continue**. | Sent only when you press **Send**, pick a choice or press **Continue**. Text up to 2,000 characters; Ctrl+C and Ctrl+D are refused. |
| **Answer route** | How an answer reaches the session that asked: **console keys** (terminal, Agency, VS Code's terminal), **VS Code's agent host**, the **Huddle Companion** extension, or the **GitHub Copilot app** through UI Automation, in the background. Huddle counts it answered when the session's own log says so, normally within about two seconds (it says *waiting* after six). | The target is verified before anything is sent, and an answer is never retyped. If a check fails Huddle does nothing and says why. |
| **Permission** | A request to run a command or similar. For sessions Huddle started itself (**New session**, source builds only) the card offers **Allow once** and **Deny**. For every other session Huddle shows the request in full, with a button to the app that asked. | Never approved for a session Huddle did not start. Approvals are one-shot, and nothing is pre-approved. |
| **Plan and progress** | The agent's own task list for the prompt it is working on: the `todos` table of the session's `session.db`, or a VS Code chat's checklist. Segments are green (done), blue (in progress), red (blocked) or grey (to do), with a percentage and the current task. It sits on top of every card and again on the session's page. | Read only. Only the latest prompt's tasks count, so old work never reads "12 of 12". |
| **Latest activity** | The part of a session's page that answers "what did I ask, and where is it?": the **latest prompt** with where it stands (Active, Needs input, Failed, Completed or Closed), the **tasks** of that prompt with their states, and **Recent activity**, the latest 10 steps the agent took with their tools and outcomes. | Read only. Prompts and agent text are always shown as text, never as markup. |
| **Subagent** | A helper that a session starts for part of its work, such as an explore, task or code-review agent. Huddle reads it from the session's own log. It is listed under **Subagents** on its parent's page with its status, and its own page, the deep dive, shows the prompt it was given and its steps. It has no card, keeps no plan and has no Hide button: it goes away with its parent. | Read only. Opening a subagent's page changes nothing in the session. |
| **Agent trail** | The window for one session, opened by the green button on its page: its plan as a graph of tasks, from where it started through what is done to what is running, and every call and step it took, oldest first, each with the command it ran or the file it touched. | Read only. It draws what Huddle already holds, and its window has a bridge of its own that can ask for that and close the window, and none of the pane's channels. |
| **Jump** | The arrow, or **Open in …** on a session's page: opens the exact VS Code tab, selects the Windows Terminal tab or raises the Copilot app window. The pane tucks into the bar. | One fixed PowerShell script that receives only numeric process ids and sanitized titles. It reads a terminal's tab names, never what is in a tab. |
| **Companion** | Huddle's small VS Code extension. It opens one chat or terminal as a tab and passes chat answers to VS Code. | A local named pipe, a random 128-bit token, four short requests, a 16 KB cap. It reads no chat content and uses no network. |
| **UI Automation** | The interface Windows screen readers use to read and operate a window. It is how Huddle answers a GitHub Copilot app session without a window popping up: it selects the session, presses the option or fills the box, then gives the keyboard back to the window you were in. | If the app's page changes, Huddle presses nothing and says where to answer. It sends no keys, uses no clipboard and never activates the app. |
| **Plugin, skill and payload** | This **plugin** adds a **skill** that installs, updates, starts and removes Huddle when you ask in plain English. Huddle itself is the plugin's **payload**: its files, with a SHA-256 for each in `payload.json`. `install.ps1` puts them on the standard Electron runtime. | Every file checked against its SHA-256, the runtime against a pinned one, HTTPS only, one run at a time per folder, no `Invoke-Expression`. Checksums prove a file is what was reviewed into this folder, not that its authors are trustworthy: that is the playground's review. |
| **Agency marketplace** | Agency's catalogue of plugins. **`playground`** is the shared one (`agency-microsoft/playground`), and Huddle is listed there. A plugin appears there a few minutes after its pull request is merged, and with `--cache-policy auto` your copy follows it. | Merging needs a reviewer who is not the author and holds the Agency Open Contributor package. The playground's own checks (security scan, shell safety, governance) run on every push. |
| **Fail closed** | The rule behind every control: when a check cannot be passed, Huddle does nothing and says why, instead of guessing. | Applies to every answer route and to the installer. |

### Screens: what you are looking at

The numbers on the pictures match the lists below them. Click a card in the pane to open its page. The pictures are screenshots of the
running app with Huddle's built-in sample data. This showcase uses PNG copies rendered from the Agency README's SVGs for portable display.

**The pane**

![The pane with seven numbered callouts: 1 the title and counters, 2 the refresh, fold, expand and put-away buttons, 3 the tabs, 4 a session card, 5 a question, 6 a permission request and 7 the menu.](docs/img/pane-anatomy.png)

1. **Title and counters.** Green: results ready. Orange: sessions that need input. Red: sessions that failed. The frame glows orange while something needs you.
2. **Refresh, fold, expand, put away.** Refresh is also **F5**. **–** folds the pane into the bar. **⤢** expands the pane to 640 pixels and then restores it; the pane's edges and lower corners can be dragged for any size, and a double click on one puts it back. **✕** puts the pane away while Huddle keeps running.
3. **Tabs.** Filter by where sessions run: All, VS Code, Agency, Terminal and Copilot app, each with its count. The strip scrolls sideways when they do not all fit.
4. **A session card.** Its name, where it runs, what it is doing and for how long. The colour and the badge show its state.
5. **A question.** Shown with the box, the buttons or **Continue** that fit it. This is where you answer. A long question is cut off after six lines, with **Show more** and **Show less**; a long option wraps over several lines; the session's page shows all of it.
6. **A permission request.** For a session Huddle started: **Allow once** or **Deny** here. For any other session: the request, and a button to the app that asked.
7. **The menu.** **⋯** holds Refresh and show hidden, Theme, Animation, Change shortcut…, Start with Windows and which copy is running.

**A session's page**

![A session's page with ten numbered callouts: 1 back to the list, 2 hide the session, 3 the progress bar, 4 the current task, 5 the chips, 6 the jump button, 7 the subagents, 8 the latest prompt, 9 the tasks and 10 recent activity. The green Agent trail button sits below the jump button.](docs/img/session-anatomy.png)

1. **Back** to the list.
2. **Hide** the session from Huddle. It comes back with **⋯, Refresh and show hidden**.
3. **Progress.** A segment for each task of the agent's plan, and the percentage.
4. **Current task.** What the agent is working on now, and where it is in the plan.
5. **Chips.** Its status, where it runs and whether it is sample data.
6. **Jump.** **Open in VS Code**, **Go to Agency session** or **Open in GitHub Copilot app** takes you to the exact tab.
7. **Subagents.** A row for each subagent the session has started, with its status. Click one to open its own page.
8. **Latest prompt.** The last thing you asked, and where it stands: Active, Needs input, Failed, Completed or Closed.
9. **Tasks.** The agent's own task list for that prompt, with each task's status.
10. **Recent activity.** The latest 10 events: each step the agent took, with the tool it used and how it ended. Closed until you open it.

Beside the jump button, the green **Agent trail** button opens the [trail of the session](#what-each-session-tells-you) in a window of its own: its tasks as a graph and everything it did, with the command or file of each call.

### Shortcuts

| Keys or action | What it does |
|---|---|
| **Ctrl+Shift+H** | Opens the pane, or tucks it away, from any program. It opens on the question if one is waiting. It is also VS Code's *Replace in Files*, so choose other keys under **⋯, Change shortcut…** if you use that. |
| **F5** | Refreshes the sessions (so does the refresh button). |
| **–** | Folds the pane into the floating bar. Drag the bar to move it. |
| **⤢** | Expands the pane to 640 pixels wide, and restores it. Drag the pane's left or right edge, its bottom edge or a lower corner to choose a size; double-click an edge to put it back, or use **⋯, Reset pane size**. |
| **✕** | Puts the pane away. Huddle keeps running, and its icon stays in the notification area. |
| **⋯** | The menu: Refresh and show hidden, Theme (Follow Windows, Light or Dark), Animation, Change shortcut…, Start with Windows, and which copy is running. |
| **Esc** | Cancels while you are choosing a new shortcut. |
| A Start menu shortcut key, for example **Ctrl+Alt+H** | Starts Huddle when it is not running; Windows launches it about three seconds after the press. Set it in the Start menu shortcut's properties. |
| `Huddle.exe --quit` | Ends the running Huddle. |

### Success criteria

How we would know Huddle works: seven measures proposed for a four-week trial with 10 to 15 volunteers. The thresholds are
proposals to agree before the trial starts, not findings.

| Criterion | How it is measured | Proposed threshold for "go" |
|---|---|---|
| **Median time to answer** an agent's question | `ask_user` start to completion in the session log, before and after | At least 40% shorter |
| **Agent wait time** per engineer-day | Sum of the waiting intervals in the session log | At least 30% lower |
| **Effort per answer** | A stopwatch study of five volunteers | One click, and fewer seconds |
| **Wrong-target answers** | Incident reports and log review | **Zero**: a hard requirement |
| **Answer success** (sent and confirmed) | Observed in the weekly check-ins until counters exist | At least 95% |
| **Weekly active use** | Volunteers running Huddle three or more days a week | At least 70% |
| **Satisfaction** | A five-question survey | At least 4 out of 5 |

## More

Further documentation is in the [Agency plugin](https://github.com/agency-microsoft/playground/tree/main/plugins/huddle).
The pictures used in this README are included in this showcase folder:

| Document | What it holds |
|---|---|
| [Solution brief](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/docs/overview.html) | Business case, architecture and technology stack, authentication and authorization flows, roadmap. It is a web page: download it and open it in a browser (GitHub shows a page's source, not the page). |
| [User guide](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/docs/guide.md) | Install, use, update and remove; troubleshooting. |
| [Engineering reference](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/docs/engineering.md) | How Huddle is built, tested and published to this folder. |
| [Security](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/docs/security.md) | The full control list and how to report a problem. |
| [Contributing](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/docs/contributing.md) | How to build, run and test Huddle, and how a change reaches this folder. |
| [Owners](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/OWNERS) | Who must review a change to this folder: Mohit Mandhre and Siddhant Rathi. They are also the plugin's authors, so ask them about Huddle (see [who owns Huddle](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/docs/contributing.md#who-owns-huddle)). |
| [Changes](https://github.com/agency-microsoft/playground/blob/main/plugins/huddle/CHANGELOG.md) | What changed in each version. |
| [Pictures](docs/img) | The screenshots used here, as PNG rendered from the Agency README's SVGs: the running app with its sample data, and two terminal windows made from real runs of the install script in a scratch profile (the user name is replaced and long lines are wrapped to fit; the older version in the update picture is a build of the payload made for it). |
