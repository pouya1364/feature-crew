# Privacy

feature-crew is a set of plain Markdown instructions. It contains no scripts,
hooks or servers. The publisher has no server and receives no data from you.

## What it reads

The agents read files in the project you run them in, along with its git status,
diff and history. The agents that can run commands also see the output of your
builds, checks and tests.

## Where that goes

What the agents read becomes part of your normal coding session and is handled
by your assistant's provider under the terms you already have with them. Nothing
goes to the publisher.

- The designer may search the web or open public pages. The search terms and
  page requests go to those services. It is instructed not to include project
  code or private details.
- The coder, tester and committer run commands from your project. Those commands
  can use the network if your project's own tools do.

## What it writes

Code and test files in your project, and local git commits you approve. If your
own rules call for it, the committer may also set the identity or signing
settings of that one repository. It is instructed never to push.

## Retention

The publisher retains nothing. Files and commits stay in your project until you
remove them.

## Contact

Questions or issues: https://github.com/pouya1364/feature-crew/issues
