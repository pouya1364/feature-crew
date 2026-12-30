# feature-crew

Four agents that take a change from idea to local commit, plus a skill that runs them in order.

| Agent | Does | Does not |
| --- | --- | --- |
| `designer` | Studies your existing UI and returns concrete design direction | Edit files |
| `coder` | Implements a plan you approved, runs build and type checks | Write tests or commit |
| `tester` | Adds and updates tests, runs them, reports real results | Change the code under test |
| `committer` | Checks the diff for secrets and stray files, writes local commits | Push or rewrite history |

## Install

```
/plugin install feature-crew --marketplace pouya1364/feature-crew
```

## Use

Run the whole crew:

```
/feature-crew:build-feature add a dark mode toggle to settings
```

It stops for your approval twice: before any code is written, and before anything is committed. The design step is skipped when a change has no UI.

You can also ask for one agent, for example "use the tester agent on my current changes".

## What it runs and sends

- The plugin is plain Markdown: no scripts, hooks or MCP servers, and it asks for no credentials.
- The coder, tester and committer run shell commands in your project, such as your build, tests and git. Your normal permission prompts apply.
- The designer may search the web or open public pages for design references. It is told not to include project code or private details.
- The plugin itself collects no data and sends nothing to its author. See [PRIVACY.md](PRIVACY.md).

The limits in the table are a mix of tool restrictions and written instructions. The designer has no edit or shell tools at all. The rules for the other three, such as "never push", are instructions, so keep permission prompts on for commands you care about.

## License

MIT
