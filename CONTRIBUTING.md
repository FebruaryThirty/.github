# Contributing

Thanks for your interest in a FebruaryThirty project! These are small home automation projects maintained on
spare time, and contributions of every size are welcome: bug reports, documentation fixes, new features.

Some projects have their own `CONTRIBUTING.md`; when they do, it takes precedence over this file.

## Reporting a bug

Open an issue with the **Bug report** template and include:

- what you did, what you expected and what happened instead;
- your hardware (Raspberry Pi model, sensor, device) and OS version;
- the relevant logs (`journalctl -u <service>` for the services).

Security issues must **not** be reported in a public issue: see [SECURITY.md](SECURITY.md).

## Suggesting a feature

Open an issue with the **Feature request** template. Explain the use case first: what you want to do at home, not
only how. Check the project's roadmap (`TODO.md` when there is one) and existing issues before opening a new one.

## Pull requests

1. For anything bigger than a small fix, open an issue first so we can agree on the approach.
2. Fork the repository and create a branch from `main`.
3. Keep the change focused, follow the existing code style, and update the README when behavior changes.
4. Run the project's tests when it has some, and test on real hardware when the change touches it.
5. Open the pull request and fill in the template.

## New contributors

Issues labeled **good first issue** are a good place to start. Questions are welcome in the issue itself.

## Response time

The projects are maintained by one person. Expect an answer within a few days, sometimes more.

## Code of conduct

Everyone taking part in these projects is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).
