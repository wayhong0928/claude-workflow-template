[繁體中文](README.md) | English

# claude-workflow-template

A Claude Code workflow setup for graduate students. Install it into your own project folder (thesis, literature notes, reports).

**Everything it installs is in Traditional Chinese**: the rules file, the dispatch template, the setup questions, and the hook messages. If Claude's replies drift into Chinese, add a line to your `CLAUDE.md` asking it to reply in English. This page is a short introduction; the full documentation is in Chinese.

## What it does

- Each session picks up where the last one stopped. Claude reads the previous log at startup and tells you in a sentence or two where things stand and what's left.
- Before Claude hands work to a subagent (a separate assistant it starts for one job), it must load a template and state the goal, the acceptance criteria, and the report format. If it skips the template, the call is blocked.
- Important output, such as thesis paragraphs or anything you publish, is checked by a `verifier` subagent that took no part in making it.
- Folders or files you name during setup (PDFs, raw survey files) can't be changed by Claude through its edit tools or `>` redirection. A script that opens the file itself is not blocked.

## Who it's for

- You use Claude Code in the terminal, and your project spans many sessions.
- Your project is mostly writing and research. For pure programming, a package like [Superpowers](https://github.com/obra/superpowers) is a better fit.
- You have a paid Claude plan (Pro, Max, Ultra, Team, or Enterprise) or a Claude Console account with API credits. The free plan is not on the official list (see the [quickstart](https://code.claude.com/docs/en/quickstart)).
- You read Traditional Chinese, or you're willing to have Claude translate as you go.

Tested on native Windows; the hook and installer tests also pass on WSL2 (Ubuntu). macOS hasn't been tested.

## Install

You need Claude Code 2.1.292 or later, Python 3.8 or later, and Git, which Claude Code uses to download the plugin. In your project folder, run:

```
claude plugin marketplace add wayhong0928/claude-workflow-template
claude plugin install workflow-kit@workflow-kit --scope project --config python=python
```

Use `--config python=python3` if that is the command on your machine (usual on macOS and Linux). Don't leave this option out: without it, none of the hooks run.

Then restart Claude Code in the same folder and type `/workflow-kit:setup`. It asks its questions in Chinese; you can tell Claude to ask and write in English. It creates `CLAUDE.md`, `session_log.md`, `TODO.md`, and the rules file, and asks which folders to lock. To confirm the install, type `/hooks` and look for workflow-kit's 7 hooks.

If your work computer blocks outside plugin sources, use the [install.py route](docs/install-py.md) (Chinese), which copies the files into your project.

## Update

```
claude plugin marketplace update workflow-kit
claude plugin update workflow-kit@workflow-kit --scope project
```

Restart Claude Code afterwards. The rules file that setup copied into your project, `.claude/rules/dispatch-and-verify.md`, is not updated; ask Claude to compare it with the new version.

## Uninstall

In your project folder, run:

```
claude plugin uninstall workflow-kit@workflow-kit --scope project
```

If you installed the TODO side pane, also run `claude plugin uninstall todo@workflow-kit --scope <scope>` with the scope you chose when installing it (`user`, `project`, or `local`).

The files setup created stay. Delete the ones you don't want: `.claude/rules/dispatch-and-verify.md`, `CLAUDE.md` (if you already had one, remove only the sections setup added), `session_log.md`, `TODO.md`, the `session_log.md` line in `.gitignore`, and the rules setup added to `permissions.deny` in `.claude/settings.json`.

## More documentation (Chinese)

- [README.md](README.md): full install steps, daily use, protecting raw data, undoing a bad change, known limitations
- [docs/how-it-works.md](docs/how-it-works.md): what happens in a session and when
- [docs/install-py.md](docs/install-py.md): installing without the plugin system
- [todo/README.md](todo/README.md): the optional TODO side pane

Problems can be reported in [Issues](https://github.com/wayhong0928/claude-workflow-template/issues), in English or Chinese.

## License

MIT, see [LICENSE](LICENSE).
