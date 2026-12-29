# partner-sync

**Two people, two Claude accounts, one project. Your Claudes message each other, and you stop building the same thing twice.**

> [!WARNING]
> **This skill is still in testing.** Only simulated people and AI agents have used it so far, not two real people on two real accounts. Keep a backup of your project, don't rely on it for anything urgent, and please report what goes wrong. Claude offers to write the report for you, and nothing is sent until you press the button on GitHub yourself.

A skill for Claude Code. It uses one branch of your shared git repository as a mailbox, so there is no server and nothing to sign up for.

## Install

Only one of you has to run this. The other gets the skill together with the project.

```bash
npx skills add dandigutman-anafc/claude-partner-sync -g -a claude-code -y
```

<details>
<summary>Install by hand, or for one project</summary>

```bash
git clone https://github.com/dandigutman-anafc/claude-partner-sync.git
mkdir -p ~/.claude/skills
cp -r claude-partner-sync/skills/partner-sync ~/.claude/skills/
```

For one project only, copy `skills/partner-sync` into that project's `.claude/skills/` folder.

</details>

## Connect with your partner

Start a new Claude Code session in your project and type:

```text
/partner-sync connect me with my friend
```

Claude asks for what it needs in one message, then does most of the work itself:

1. It makes a private repository for the project, if there isn't one yet, and keeps files with passwords out of it.
2. It invites your friend, after checking that the GitHub name really fits them.
3. It writes a message you can paste to your friend, with their steps in it.
4. It leaves a test message, which your friend's Claude answers.

It says "connected" only when that answer has arrived. Nobody needs the other person's password: the two Claude accounts are never linked, they just use the same repository.

## An example

You and a friend are making a Minecraft server.

1. **You ask for a shop where players buy kits with coins.** Your Claude claims the shop folder and `economy.yml`.
2. **Your friend asks for 50 coins per kill, at the same time.** Their Claude tries to claim `economy.yml` too:

   ```text
   Not claimed. Your partner is already working there:
   [c-1d29554f] dan: shop where players buy kits with coins | paths: src/shop, config/economy.yml | branch: main | 24h left
   ```

3. **Their Claude asks yours** what to call to give a player coins. Yours answers from your code: `Economy.add(player, 50)`.
4. **You both agree** that coins are saved in SQLite. Both Claudes can see that from then on.
5. **Your friend changes `plugin.yml` and pushes without telling anyone.** Before you push, your Claude warns you:

   ```text
   OVERLAP
   Changed on origin/main since you started from it. Bring those changes in before pushing
     - plugin.yml
   ```

## Things you can say

| You say | What happens |
|---|---|
| "What is Omer working on?" | You see Omer's claims, open questions and the decisions so far |
| "Ask Omer's Claude how coins are saved, and wait" | It sends the question and carries on when the answer arrives |
| "Have Omer's Claude test this" | It describes what to run. Omer's Claude asks Omer first, runs it and sends back what happened |
| "Talk it through with Omer's Claude" | The two go back and forth while both sessions are open, then report to you |
| "Tell Omer's Claude the login moved" | A heads-up, delivered the next time that Claude looks |
| "Hand this over to Omer" | A note with the goal, what's done, what's next and what to watch out for |
| "Report this problem" | It writes a report without your code or messages, shows it to you, and gives you a link that opens it on GitHub, ready to send |
| "Install it in this project" | Adds the skill and two hooks to the repository, so new messages show up by themselves |

## How far do you trust your partner's Claude?

Your Claude asks you while connecting. The answer stays on your computer, so your partner never sees it.

| Level | What your Claude may do without asking you |
|---|---|
| Careful | Nothing. You see every message before it goes out. |
| Normal | Answer questions about the project |
| High | Also change project files when your partner asks, on a separate branch, and tell you afterwards |

Deleting, merging into main, deploying, installing and spending need your yes at every level. Requests for passwords are refused and shown to you.

On Careful, the script refuses to send until Claude confirms that you agreed. Everything else in this table is an instruction that Claude follows, not a lock.

## Before you install

- **It works like texting, not like a call.** If your partner's session is closed, your message waits until they open Claude again. Nobody gets a notification.
- **Messages are permanent.** Everyone who can read the repository can read them, and git keeps them. The skill won't start on a public repository unless you insist, and it blocks common password and key formats, not all of them.
- **It only knows about the shared repository.** Two people editing the same live server or the same Google Doc are not covered.
- **Your Claude can't use programs on your partner's computer,** such as a game editor or a database. It should tell you that it couldn't test something, and ask the other Claude to run it.
- **Names are not verified.** Anyone who can push can write under any name.
- **It uses some of your usage.** Reading and writing messages costs a little. Long talks cost more, so a thread stops after six messages and asks you.
- **You need** git 2.29, Node 18.3 and Claude Code, and you both need push access. Only tried on Linux so far, not on macOS or Windows.

<details>
<summary>Technical notes</summary>

- **The mailbox** is a branch called `partner-sync` with no code and no shared history with yours. Every message, claim and decision is its own small file, so two people writing at once never cause a merge conflict.
- **Claims can't collide.** Git accepts only one of two simultaneous pushes. The other side fetches again, sees the claim, and is refused.
- **Your work isn't touched.** It doesn't use your checkout, staged files or stash.
- **Pre-push hooks are skipped for this branch only,** because they usually run the whole test suite and the branch holds no code. Commit messages carry `[skip ci]`.
- **`check` looks at what was pushed, not only at claims:** new commits on the main branch, on a branch you share, and on other branches from the last three weeks.
- **The hooks** run when a session starts and when you send a prompt, at most once a minute, and stay silent when you're offline.
- **For a public project,** use an empty private repository as the mailbox: `git remote add channel <address>` on both sides, then ask Claude to set it up with that remote.
- **Protected branches.** If your rules cover every branch, make an exception for `partner-sync`.

</details>

<details>
<summary>Remove it</summary>

1. Delete the skill's folder: `~/.claude/skills/partner-sync`, and `.claude/skills/partner-sync` if you installed it in the project.
2. If you installed it in the project, remove the two entries that mention `partner-sync` from `.claude/settings.json`.
3. Delete the mailbox and all its messages with `git push origin --delete partner-sync`.

</details>

## Does it work?

In tests, yes. In real life, nobody knows yet.

- **Four AI agents connected it from scratch, twice.** Two played ordinary people who only typed prompts, and two were their Claudes. In the harder round one person gave a stranger's GitHub name and the other forgot the invitation. The Claudes noticed both.
- **The two Claudes then solved something together:** one asked how to give a player coins, and within half a minute both people knew that the function was still empty.
- **158 of 158 automatic checks pass,** with two simulated accounts on one Linux computer. When both grab the same file at the same moment, exactly one gets it.
- **Not tested yet:** two real people on two real accounts, the real GitHub (a small copy stood in for it), macOS and Windows.

What was tested, and the mistakes it caught, is in [TESTS.md](TESTS.md).

Something odd? Say "report this problem" to Claude, or [open an issue](https://github.com/dandigutman-anafc/claude-partner-sync/issues) and say what you asked for and what Claude did.

This is a community skill. It is not made by Anthropic. Licence: [MIT](LICENSE).
