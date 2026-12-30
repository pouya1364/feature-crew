# feature-crew

Four agents that take a change from idea to local commit, plus a skill that uses them in order.

| Agent | Does | Does not |
| --- | --- | --- |
| Designer | Studies your existing UI and returns concrete design direction | Edit files |
| Coder | Implements a plan you approved, and checks that it builds | Write tests or commit |
| Tester | Adds and updates tests, runs them, reports real results | Change the code under test |
| Committer | Checks changes for sensitive values and stray files, writes local commits | Push or rewrite history |

## Use

Ask for the whole crew in your own words, for example "use the feature crew to add a dark mode toggle".

It stops for your approval twice: before any code is written, and before anything is committed. The design step is skipped when a change has no UI.

You can also ask for one agent, for example "have the tester check my current changes".

## What it does on your computer

- The plugin is plain Markdown. It contains no code of its own and asks for no passwords or keys.
- The coder, tester and committer run commands in your project: your build, your tests and version control. Your normal approval prompts apply.
- The designer may search the web or open public pages for design references. It is told not to include project code or private details.
- The plugin itself collects no data and sends nothing to its author. See the [privacy policy](PRIVACY.md).

The limits in the table are a mix of tool restrictions and written instructions. The designer has no tools for editing files or running commands. The rules for the other three, such as never pushing, are instructions, so keep approval prompts on for actions you care about.

## License

MIT
