# Set up a class agent

[Back to the README](../README.md)

Install [Git](https://git-scm.com/downloads) and [Node.js 18 or later](https://nodejs.org/en/download). The Canvas helper uses Node's built-in `fetch`. You can [install OpenCode](https://opencode.ai/docs/installation/) now or let the installer offer to do it.

## Choose an installation method

OpenCode reads this configuration from `~/.config/opencode`. Changes here can affect every project. If you already have a setup you want to keep, back it up and compare the files before merging anything.

### Installer

The installer moves an existing configuration to a timestamped backup, then creates a new local Git repository. It prepares `CONTEXT.md` and `canvas/.env`. You can leave the login blank and fill it in later.

Download the [PowerShell script](../install.ps1) or [shell script](../install.sh) and review it. Run the appropriate command from the folder where you saved it.

**Windows PowerShell**

```powershell
.\install.ps1
```

**macOS or Linux**

```sh
bash install.sh
```

For an alternate destination, use `-ConfigDir` in PowerShell or set `CONFIG_DIR` in the shell. `SKIP_PROMPTS=1` skips confirmation, including the prompt about moving an existing configuration. Leave it unset on your first run.

Continue with [Check your login](#check-your-login).

### Manual installation

Use this method with an empty or absent destination. If you already have a configuration, clone to a separate folder and compare the files first.

**Windows PowerShell**

```powershell
git clone https://github.com/DTA-Projects/opencode-class-agents.git "$HOME/.config/opencode"
Set-Location "$HOME/.config/opencode"
Copy-Item CONTEXT.example.md CONTEXT.md
Copy-Item canvas/.env.example canvas/.env
```

**macOS or Linux**

```sh
git clone https://github.com/DTA-Projects/opencode-class-agents.git "$HOME/.config/opencode"
cd "$HOME/.config/opencode"
cp CONTEXT.example.md CONTEXT.md
cp canvas/.env.example canvas/.env
```

This clone still points to the public template. Check the remote before using any sync command.

## Check your login

Follow [Canvas credentials](credentials.md) to fill in `canvas/.env` if needed. From the configuration directory, run

```sh
cd canvas
node canvas.mjs whoami
node canvas.mjs courses
```

Check that you recognize the account and can find your course. Keep the numeric ID handy.

## Add a course

1. Open the configuration folder and copy `agents/template.md` to `agents/calculus.md`.
2. Describe when to use this agent. For example, a calculus agent might explain a derivative one step at a time and cite the relevant textbook section.
3. Replace each `<COURSE_ID>` in the copy. Test `node canvas.mjs assignments 12345` in the `canvas` directory with the actual ID.
4. Put the textbook in `~/Documents/++Textbooks` or edit the path in both `opencode.jsonc` and the agent. Copy the book separately to each machine.
5. Review the shared instructions in `CONTEXT.md`. Restart OpenCode and compare the agent's next assignment with the result from step 3.

## Sync between computers

This step is optional. The PowerShell script checks both `~/.config/opencode` and `~/Documents/Study Materials`. It skips folders without a Git repository. A push runs `git add -A`, which stages new files, edits and deletions.

**Keep `canvas/.env` local on every machine.** Before you use sync, run these checks in the configuration folder.

```sh
git remote -v
git check-ignore -v canvas/.env
git ls-files -- canvas/.env
git status --short
```

The ignore check should show a matching rule. The tracked-file check should print nothing. If either check fails, stop and fix the ignore rule or tracking first. If a credential was published, revoke it.

Create an empty private remote. If there's no `origin`, use `git remote add origin PRIVATE_REPO_URL`. If the clone still points to the public template, use `git remote set-url origin PRIVATE_REPO_URL`. Substitute your private URL and verify it with `git remote -v`. Review the history and changes before the first push and set the upstream with `git push -u origin HEAD`. Check the notes repository separately.

| Command | Effect |
| --- | --- |
| `/sync pull` | Pull with rebase and autostash. Resolve conflicts before editing. |
| `/sync push` | Stage changes, commit and push. |
| `/sync` | Pull first, then commit and push. |
| `/sync-here` | Work in the current repository instead of the two fixed folders. |

Finish syncing one machine before you edit on another. Keep live folder sync away from the Git checkout. Leave `~/.local/share/opencode` and `~/.local/state/opencode` on each machine because they can contain credentials and session history.
