# Ambit

> **ambit** /ˈæmbɪt/ *noun* - the scope, extent, or bounds of
> something. From Latin *ambitus*, "circuit", from *ambire*, "to go
> round".

A small tool for running an agent in a container with a narrow view of
your project, delimited by a filesystem subtree.

To run, give it the project to work on, followed by any additional
directories you want the agent to see (other projects, tools, etc.):

    $ ambit path/to/project path/to/additional1 path/to/additional2 ...

Next, just follow the agent CLI instructions on how to authenticate
and start working. Without arguments, `ambit` starts in an empty
working directory.

The agent is launched in the first directory and does not see anything
outside of the given ones. Each directory has the same path inside the
container as on the host, and is also linked as `~/workspace/<name>`
for easy navigation. If the name is already taken, the link is named
`<name>-1`, `<name>-2`, etc.

Options can go anywhere on the command line:

- `-r`/`--rebuild` - rebuild the container image before running, to
  pick up the most recent packages or a change in the `Containerfile`.
  The image is built automatically the first time it is needed.

- `-s`/`--shell` - start a shell in the container instead of the
  agent, for example to inspect the environment.

- `-h`/`--help` - show the help message and ignore everything else.

The agent config/state is kept in `~/.ambit/claude` on the host,
separately from the host's own `~/.claude`. It is shared by all
sessions, so you only need to log in once, and can run several
sessions at the same time, even on the same project.

Memories and sessions are stored per project, based on the path of the
first directory. For example, for `/home/me/project` they are in:

    ~/.ambit/claude/projects/-home-me-project/

Note that because the state is shared, an agent working on one project
can read the sessions and memories of the others, and change the
settings they use.
