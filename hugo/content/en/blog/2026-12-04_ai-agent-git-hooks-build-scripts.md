---
translationKey: ai-agent-git-hooks-build-scripts
title: "AI Agents: Code Execution via Git Hooks and Build Scripts"
description: "An AI agent with write access to a repository can plant code that runs on the host and shows up in no diff."
heading: "AI Agents and the Code No Diff Shows"
date: 2026-12-04T20:00:00+01:00
draft: true
---

In February I described why I [run AI CLIs in a VM rather than a container]({{< ref "/blog/2026-02-08_ai-agent-security" >}}). The security boundary then sits at the hypervisor, and of the host's file system the agent sees only the project directory I share with it.

Since then I have been working with a coding agent in a macOS VM on an Xcode project. Along the way I realized that this shared folder is the weakest point of the setup. Much of what the agent writes there is later executed on the host. That takes no exploit, only ordinary tools that run files from the repository: Git, the IDE and the build system.

The risk isn't new: build scripts have always run code. What is new is an AI agent that can be steered through prompt injection and has write access to the repository on disk. It can plant Git hooks and Git configuration, which `git clone` never copies, and put code where no review looks: in `.git/` and in ignored folders.

If the agent runs directly on the host instead of in a VM, the same applies: whatever it writes into `.git/config` or an ignored IDE folder is later executed by a process outside its sandbox.

## Git Hooks, Build Scripts and AI Agents

### What a Review Sees and What It Doesn't

The usual workflow: the agent works in the shared repository, I read the diff, then I build and commit on the host. A diff, however, only shows changes to tracked files.

| What the agent writes | Visible in the diff | Runs on the host |
| --- | --- | --- |
| Changes to source code, build files and tracked IDE configuration | yes | on build, run or test |
| New files | no, only in `git status` | on build, if the build system picks up the folder |
| Files in ignored paths, such as per-user IDE configuration or dependencies | no | when the IDE, the build or the tests load them |
| Files under `.git/`: hooks and configuration | no | on the next Git command |

The first row can be handled by careful reading, except for binary files such as `gradle-wrapper.jar`, which the diff only shows as "Binary files … differ". New files are easy to miss. The last two rows are the real problem.

### Git Hooks and Git Configuration

Hooks in `.git/hooks/`, such as `pre-commit` or `post-checkout`, are the best-known place where Git starts other programs. Less well known is how many keys in the repository's own `.git/config` can do the same. A selection:

| Key | Runs on |
| --- | --- |
| `core.fsmonitor` | almost every command that reads the working tree: `status`, `diff`, `add`, `commit` |
| `core.hooksPath` | like hooks, from any other folder |
| `core.pager`, `pager.<command>` | every paged output: `log`, `diff`, `show` |
| `core.editor`, `sequence.editor` | `commit` without `-m`, `rebase -i` |
| `core.sshCommand` | `fetch`, `pull`, `push` over SSH |
| `filter.<name>.clean`, `smudge`, `process` | `add`, `status`, `checkout`, together with a line in `.gitattributes` or `.git/info/attributes` |
| `credential.helper` | anything that needs credentials over HTTPS. After a login it also receives the credentials from the other helpers. |
| `include.path`, `includeIf` | every command: loads another configuration file, even from outside `.git/` |

As a rule of thumb: if a key's value is a command, Git runs it at some point.

If you need more information, see the Git documentation on [git config](https://git-scm.com/docs/git-config) and [hooks](https://git-scm.com/docs/githooks).

None of this is tracked, so it shows up neither in the diff nor on GitHub. A command in `.git/config` runs on the host with the next `git status`, and you don't have to type it yourself: many shell prompts run it when you change into the directory, and IDEs keep querying Git while the project is open.

Git's own protection, `safe.directory`, doesn't apply either. It checks who owns the repository directory, not who owns the files inside it.

Switching things off doesn't help reliably. The repository's own configuration overrides a global `core.hooksPath`, a `git -c` wrapper covers only your own shell and not IDEs or prompts, and filters can't be switched off across the board because their names are arbitrary.

### Build Scripts and Ignored Files

Building someone else's project means running their code, with or without AI: `build.gradle` when IntelliJ imports a project, `postinstall` in npm, run script phases and package plugins in Xcode, and the tests themselves. IntelliJ and VS Code ask whether you trust a project, but only once per folder. Later changes by the agent trigger no prompt.

An agent adds two things. Such changes appear faster than you can read them. And the agent can put them in paths no diff shows.

An example from Xcode: a scheme can run a shell script before and after build, run or test. If the scheme sits under `xcuserdata/`, which practically every project ignores, it appears in no diff. If the user in the VM has the same name as on the host, Xcode in the VM even writes the per-user folder that Xcode on the host reads. I haven't found a prompt in Xcode for such scheme actions.

The same goes for dependencies. When the agent installs packages in the VM, folders such as `.build`, `node_modules` or `.venv` end up in the shared folder. On the host they run with the next `swift test`, `npm test` or `pytest`.

Some tools don't even wait for the build. IntelliJ syncs a Gradle project after changes from outside and runs the build scripts while doing so. VS Code can start tasks when a folder is opened. And configuration files such as `.claude/settings.local.json`, `.mcp.json` or `.vscode/settings.json` can start commands or grant permissions as soon as an agent or VS Code on the host opens the same folder.

## Countermeasures

There are three levels, from the weakest to the strongest.

### Instructions to the Agent

The agent's project configuration forbids it to write under `.git/`, to set Git configuration and to put files into ignored folders. These are instructions to a model, not locks: a prompt injection from a build log or a README can override them. They make mistakes less likely, but they can't prevent them.

### Checks on the Host

Before Git or an IDE touches the repository on the host, I check `.git/`. I call this the **Git Compromise Check**. It only tells you something under three conditions:

1. The agent has stopped writing. Stop the VM or disconnect the shared folder until you have read the diff and built.
2. Nothing on the host calls Git on its own. Close the IDE project and avoid shell prompts that run Git in the directory.
3. There is a baseline. Right after cloning, before the VM sees the repository, copy `.git/` without its objects to a place outside the shared folder.

```sh
R=~/path/to/repository
B=~/git-baseline/repository

# once, right after cloning
mkdir -p "$B"
rsync -a --exclude objects "$R/.git/" "$B/"

# before every Git command
diff -r -x objects -x refs -x logs -x index -x packed-refs \
  -x HEAD -x ORIG_HEAD -x FETCH_HEAD -x COMMIT_EDITMSG \
  "$B" "$R/.git" | cat -v
```

Expected: no output. Explain every line before Git runs. If you deliberately change your own configuration, copy the baseline again afterwards. Only then comes Git, in this order:

1. Look at new and ignored files: `git status --short --ignored --untracked-files=all`. Without `--untracked-files=all`, Git shows an ignored folder as a single line, even if new files are inside.
2. Read the diff.
3. Build.

Even this isn't complete. The check only covers `.git/`, and `git status` doesn't show a changed file in an ignored folder either. So before the first build on the host, delete the ignored folders that can be regenerated, such as `xcuserdata/`, `.build` or `node_modules`. You lose a few personal Xcode settings this way.

### No Writable Shared Folder

The strongest option is a setup in which the agent doesn't write to the host's disk at all. The agent works in its own clone on the VM's disk and pushes to a remote. Only tracked files reach the host. Hooks, Git configuration and ignored files stay in the VM.

That doesn't make tracked files harmless. Some tools run code as soon as you check out. Hook managers such as husky keep their hooks tracked in the repository, and IntelliJ syncs Gradle after a branch switch. So read the diff before checking out, not just before building:

```sh
git fetch origin
git diff HEAD...origin/<branch>
```

The price is a token inside the VM. On GitHub, limit a fine-grained token to one repository, leave out the workflows permission and give it a short expiry. The agent can still change the build scripts and tests your workflows run and trigger them with a push, so keep CI secrets in environments that require a human's approval. Simpler still is a fork of your own without secrets, from which you merge the changes yourself.

Where the agent only needs to read, such as skills or reference data, mount the shared folder read-only. In Lima, the `writable` flag of each mount decides this.

## Conclusion

A writable shared folder is handy for setting up a project. As a permanent workplace for an agent, its own clone in the VM is safer, because code then reaches the host only through a remote. If you keep the shared folder, stop the agent, run the Git Compromise Check and look at new and ignored files before Git or the IDE on the host runs anything. Either way, read the diff before you build, and with the agent in its own clone, before you even check out.
