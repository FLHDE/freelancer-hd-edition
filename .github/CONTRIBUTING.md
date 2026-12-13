# Contributing to Freelancer: HD Edition

Thank you for your interest in contributing to Freelancer: HD Edition! The mod is the result of many people in the Freelancer community working together to create the most comprehensive vanilla improvement for Freelancer, and every contribution helps.

## Table of Contents

- [Project Philosophy](#project-philosophy)
- [Before You Start](#before-you-start)
- [Ways to Contribute](#ways-to-contribute)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Features](#suggesting-features)
- [Submitting Pull Requests](#submitting-pull-requests)
- [Guidelines for Changes](#guidelines-for-changes)
- [Credits and Licensing](#credits-and-licensing)
- [Getting Help](#getting-help)

## Project Philosophy

Freelancer: HD Edition aims to improve every aspect of Freelancer while keeping the look and feel as close to vanilla as possible. Keep this in mind when contributing:

- **Stay true to vanilla.** Improvements should feel like they could have been part of the original game.
- **Make bigger changes optional.** Changes that noticeably alter the original experience should be offered as an option rather than forced on every player.
- **Keep multiplayer compatibility.** The mod must remain fully compatible with vanilla servers.

## Before You Start

- **Discuss major features first.** If you want to contribute a major feature, always open an issue or ask on [Discord](https://discord.gg/HkAeTaFVQk) before you start working on it. This prevents misunderstandings and makes sure we agree that the feature is something we want to add to the mod.
- **Small changes can go straight to a pull request.** Small changes, such as basic bug fixes, do not need to be discussed first. You can [open a pull request](#submitting-pull-requests) directly.
- **Ask before working on an existing issue.** If you want to work on an issue that has not been assigned to anyone yet, ask first by leaving a comment on the issue or on [Discord](https://discord.gg/HkAeTaFVQk). This prevents multiple people from working on the same thing. If an issue is assigned to someone but has not seen any activity for a long time, you are also welcome to leave a comment asking whether you can take it over.

## Ways to Contribute

- Report bugs in the mod or in vanilla Freelancer
- Suggest new features or improvements
- Fix bugs and submit pull requests
- Improve textures, models, effects, or other assets
- Work on plugins or other code (see [Credits and Licensing](#credits-and-licensing) for the requirements for compiled code)
- Improve the installer in the [Freelancer: HD Edition Installer](https://github.com/FLHDE/freelancer-hd-edition-installer) repository
- Correct text, infocards, and other in-game strings in the [Text Strings Revision](https://github.com/FLHDE/freelancer-text-strings-revision) repository (once merged there, the changes will eventually make their way into this repository as well)
- Help test new changes and releases
- Help other players on [Discord](https://discord.gg/HkAeTaFVQk)

Want to change an existing plugin? [CREDITS.md](../CREDITS.md) links to the repository or source of every plugin, so you can contribute your changes there.

## Reporting Bugs

Before reporting a bug:

1. Make sure you are using the [latest release](https://github.com/FLHDE/freelancer-hd-edition/releases/latest). Note that older versions of the mod are not supported.
2. Check the [Wiki](https://github.com/FLHDE/freelancer-hd-edition/wiki) for known issues and troubleshooting steps.
3. Search the [existing issues](https://github.com/FLHDE/freelancer-hd-edition/issues) to see whether the bug has already been reported.

When [opening a new issue](https://github.com/FLHDE/freelancer-hd-edition/issues/new), please include:

- System specifications
- Whether you used the installer or a basic installation
- The installer options you selected, if you used the installer
- A clear description of the problem and what you expected to happen instead
- Steps to reproduce the problem
- Screenshots, videos, and/or the game's log file (`FLSpew.txt`, located in `%LocalAppData%\Freelancer`) if relevant
- Whether the bug also occurs in vanilla Freelancer, if you know

## Suggesting Features

Feature requests are welcome too. [Open an issue](https://github.com/FLHDE/freelancer-hd-edition/issues/new) and describe:

- What you would like to see added or changed
- Why it would improve the game
- Whether it should be optional, keeping the [project philosophy](#project-philosophy) in mind

You may also request features and discuss ideas on [Discord](https://discord.gg/HkAeTaFVQk) and in [Github Discussions](https://github.com/FLHDE/freelancer-hd-edition/discussions).

## Submitting Pull Requests

1. **Fork** the [repository](https://github.com/FLHDE/freelancer-hd-edition) and **clone** your fork with `git clone`.
2. **Make your changes** and test them in-game.
3. **Commit** your changes with clear, descriptive commit messages.
4. **Push** your commits to your fork and [open a pull request](https://github.com/FLHDE/freelancer-hd-edition/pulls) against the `main` branch of this repository.
5. **Describe your changes** in the pull request: explain what you changed and why. Link any related issues and add screenshots for visual changes.

### Automated checks

Every pull request is automatically checked with [FLScan II](https://github.com/FLHDE/FLScan-2), which scans the mod's files for errors. Warnings are treated as errors, so please make sure all checks pass before asking for a review. If a check fails, open the workflow log on GitHub to see what FLScan II reported.

### Patching binary files

If you want to apply a hex edit to one of the binary files used in the mod (such as `Common.dll` or `Freelancer.exe`), **do not patch the binary yourself**. Binary files cannot be merged, so patching them directly easily leads to merge conflicts. Instead, add an entry for each edit to [`FLDOCS/BinaryEdits.patch`](../FLDOCS/BinaryEdits.patch), following the format and instructions at the top of that file.

Once your pull request is merged, the edits are automatically applied with [FLStaticPatch](https://github.com/FLHDE/FLStaticPatch). If the patch file contains an error, such as an incorrect original value, FLStaticPatch stops and the edits are not applied, so double-check your entries. You can test your edits locally by applying them manually, but do not commit the patched binaries.

## Guidelines for Changes

- **Keep pull requests focused.** One pull request should address one fix or feature. Smaller pull requests are easier to review and merge.
- **Test your changes in-game.** Test in singleplayer and, where relevant, in multiplayer.
- **Keep the line endings intact.** `.ini` and `.fl` files use CRLF line endings. Git handles this automatically through the repository's `.gitattributes`, so make sure your editor does not change them.
- **Follow the existing style.** Match the formatting, naming, and comment style of the files you edit.
- **Do not add unrelated changes.** For example, do not reformat files you did not otherwise change.

## Credits and Licensing

- By submitting a contribution, you agree that it will be distributed under the project's [license](../LICENSE.txt). Open source software you contribute, such as a plugin, remains under its own license.
- Only submit work that you made yourself or that you have permission to use. If your contribution includes work by others, credit the original author(s) and make sure their terms allow it to be included.
- Contributions that include compiled code, such as plugin DLLs, must be [open source](https://opensource.org/osd). The source code must be publicly available under an [open source license](https://opensource.org/licenses?categories=popular-strong-community).
- Contributors are credited in [CREDITS.md](../CREDITS.md). Mention in your pull request how you would like to be credited.

## Getting Help

If you have questions about contributing, join the [Freelancer: HD Edition Discord](https://discord.gg/HkAeTaFVQk). We are happy to help!
