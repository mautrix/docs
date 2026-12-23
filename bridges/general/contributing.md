# Contributing guidelines
These guidelines apply to all mautrix bridges, as well as other associated
projects like the mautrix libraries, whatsmeow, meowlnir, and gomuks.

## Making pull requests
For any non-trivial changes (more than a few lines), you must join the Matrix
room linked in the project readme and briefly explain your plan to confirm that
it makes sense and is wanted. Failure to do so may result the PRs in being
ignored and/or closed without further comment. The Matrix room is also preferred
in case discussion about the contribution beyond basic code review is necessary.
Note that the existence of an open issue does not imply that a change is wanted.

Updating the changelog file is not necessary when making a pull request. That
will be done separately when a release is being made.

Pull requests may be missed and/or forgotten for extended periods of time,
especially if they involve more complicated changes. Feel free to remind us in
the appropriate Matrix room if it seems like nothing is happening. Pinging on
GitHub is **not** recommended.

In case a PR has too many things to fix, it may be rewritten instead of
reviewed. If that is something which would offend you, please don't open a PR.

## Use of AI
In general, you can use AI to help with contributions. However, AI slop is not
accepted.

The author is accountable for the code. You must understand all changes that
were made. Authors are also expected to test their changes (if applicable), and
understanding changes generally means testing them yourself, not asking AI to do
it. All PRs are held to the same (relatively high) standards for code quality,
architecture, etc regardless of whether AI is used.

AI should not be used for communicating with humans. This means things like
issues, pull request descriptions and comments should be written by yourself,
not an AI. Code comments are also meant for humans. The kind of redundant
comments that some LLMs love generating are not permitted.

## Development instructions
The latest version of Go is recommended, but using the previous version is fine
too. Go only supports the last two releases, so anything older than that is
[EOL](https://endoflife.date/go) and will not work.

Since the bridges use cgo, you'll also need a C compiler and libolm-dev installed
(though libolm-dev can be bypassed by using `-tags goolm`). For Signal, you can
either install Rust, or just download `libsignal_ffi.a` from the CI to avoid the
Rust dependency (see [normal Signal setup instructions] for that).

[normal Signal setup instructions]: https://docs.mau.fi/bridges/go/setup.html?bridge=signal#option-3-compiling-manually

You should install [pre-commit] and run `pre-commit install` in the repo before
committing to have linters run automatically. You can also run `pre-commit run -a`
before pushing to lint everything. Finally, you can let GitHub actions run the
linters for you after pushing, but it's usually more effort to go back and fix
things at that point.

Running the pre-commit checks locally requires some tools to be installed:

```
go install golang.org/x/tools/cmd/goimports@latest
go install honnef.co/go/tools/cmd/staticcheck@latest
go install github.com/beeper/pre-commit-go/bridgelint@latest
```

[pre-commit]: https://pre-commit.com/

Using Linux or macOS is recommended for development. Windows is generally not a
supported environment for anything, so WSL is likely necessary if you're
running Windows.

A local Synapse instance is useful for testing bridges. Alternatively, you can
sign up for [Beeper] and use [bridge-manager] to run local bridges against the
Beeper servers (there's a convenient `--local-dev` flag for `bbctl run`).

[Beeper]: https://beeper.com
[bridge-manager]: https://github.com/beeper/bridge-manager

## Code style
See <https://beeper.notion.site/Beeper-Go-Guidelines-ae943532d96f4ad6a614baf836c073eb>
