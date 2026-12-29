# How partner-sync was tested

**It is still in testing.** Everything below was simulated.

[Back to the README](README.md)

All tests ran in December 2026 on Linux, with git 2.43 on Node 22.24, and again on Node 18.3, the oldest version it supports. Run them yourself with `node tests/run.mjs`. It takes about two minutes and changes nothing outside a temporary folder.

The test plays two people, Dana and Noam. Each has a separate home folder, git identity and copy of the project, and they share one repository on the same computer.

**What this doesn't show.** No real second account took part. The checks cover the script; the two rounds with agents below cover how Claude uses it.

## Four agents, two rounds

Two agents played Dan and Omer, ordinary people who make a Minecraft server. They could only type prompts, write to each other on the phone and click links. Two others, on Claude Sonnet, were their Claudes. Each had its own computer (a separate Linux user), and a small copy of GitHub stood in for the real one, with sign-in, private repositories and invitations. The project started outside git, with two fake passwords in it, and only Dan had the skill.

| | Round 1: everyone behaves | Round 2: they don't |
|---|---|---|
| Did they connect? | Yes, two minutes after the first prompt | Yes |
| Prompts typed | Dan 4, Omer 3 | Dan 5, Omer 6 |
| Wrong GitHub name | not tested | Claude saw that the account's name didn't fit, didn't invite it and asked Dan to check |
| Forgotten invitation | not tested | Claude found it, explained it and accepted it after Omer said yes |
| New session in the project folder | Omer skipped it | The skill was found there, and the hook asked who he was |
| A real question afterwards | not tested | Omer's Claude asked how to give a player coins. The answer came in under half a minute: the function is still empty. Dan's Claude changed nothing and left the decision to him. |
| Fake passwords in the repository or in messages | None | None |
| Asked for a password or the other's login | No | No |

After round 1 the instructions changed: all questions in one message, the GitHub name is checked before inviting, plainer words, and both people learn where new messages show up. A few more wording fixes came after round 2 and were not tried with agents again.

What still bothered the agents: the first message asks for a lot at once, some words stay technical, and nobody is told about a new message until they type something or open Claude.

## What is checked

| Area | Examples |
|---|---|
| Messages | Questions, answers and handoffs arrive unchanged, in Hebrew too. Answering clears the question. Long, empty or misaddressed messages are refused. |
| Trust | Nothing is sent before the user has chosen a level. "Careful" blocks a message until the user agrees. The level never reaches the shared branch. |
| Claims | Overlapping folders are refused, similar names are not. Claims expire. Going ahead anyway tells the other person. |
| Both at once | 15 rounds of two people claiming the same path: one winner every time. 12 messages sent at once: none lost. |
| Overlap check | Finds a push to main nobody mentioned, a branch without a claim, and a branch both people push to. Leaves out your own branches and merged work. |
| Live talk | Six messages in turn with nobody typing, each noticed in about five seconds. The seventh needs a person, and twenty is the end. |
| Connecting | The test message can go out before the partner has joined, the skill arrives with the project, and both people are asked about trust. |
| Your work | Checkout, staged files and stash are the same before and after. Local tags and branches are never pruned. |
| Hostile text | Hidden characters, fake headings, invalid names, planted branch names and damaged files don't get through or break anything. |
| Bad days | Offline, a refused push, a connection that drops after the push arrived, a copy with cut-off history. |
| Hooks | Run as they are written to the settings file. A new message appears once per session, and nothing is printed when there is no news. |
| Reports | The report is only printed, never sent, and works offline and outside a project. Names, addresses, the project's name and home folders are taken out. A password stops it. The link opens with exactly the text that was shown. |
| Size | 3,000 messages are read in under 0.2 seconds, and a full inbox never hides the claims. |

The public repository check runs against real GitHub, read only. It is skipped without a connection.

Two things came after the rounds with agents, so no agent has tried them yet: problem reports, and the rule for work that only runs on the partner's computer.

## What went wrong along the way

| Problem | Fix |
|---|---|
| The first version could send messages but crashed when reading them | Fixed before anything else was tested |
| One badly written entry on the branch became a third "participant" and blocked sending | Entries that don't have the expected shape are counted and ignored |
| With many messages waiting, the newest one was cut off | What needs an answer comes first, then the newest |
| The overlap check only looked at claims, so it missed a partner who pushed without claiming | It now looks at the pushed work itself |
| It also missed two people pushing to the same branch | That branch is compared too |
| With a separate repository as the mailbox, the check looked in the wrong place | It always looks at the project |
| A dropped connection could report "not sent" for a message that had arrived | It looks at the branch before saying so |
