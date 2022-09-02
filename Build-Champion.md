This role is inspired by the role in the vscode repo. This page is primarily a copy of vscode's [Build Champion wiki page](https://github.com/microsoft/vscode/wiki/Build-Champion), edited to be relevant to vscode-jupyter.

## Responsibilities

- Daily: [Triage all failed builds](#triage-non-green-builds)
- On the following Monday: Hand over the role to the next person

This page describes the Build Champion role. This is a weekly rotating role within the team.

## Triage non-green builds

👉 The main role of the build champ is to ensure our build remains trusted by driving down flakiness and to reduce team randomization.

At least once per day, the build champ should review the builds for [commits going into the `main` branch](https://github.com/microsoft/vscode-jupyter/commits/main), and investigate any that didn't pass. 

**Test failure:**
If it looks like the test failed because of the linked change, ping the committer.
If it looks like the test flaked, you can search for [issues with the "flaky test" label](https://github.com/microsoft/vscode-jupyter/issues?q=is%3Aopen+is%3Aissue+label%3A%22flaky+test%22) to find an existing issue and comment on it, or open a new one. You can skip the test if it flakes multiple times, or skip it immediately.

**Compile failure:**
If this was a recent failure and the "Changes" seems relevant, ping the committer if they have not yet commented.


## Appendix

### Area owners

If you're unsure who owns an area, you can check the [ownership file](https://github.com/microsoft/vscode-jupyter-internal/blob/main/assignments/code-ownership.md) or git history.

### Useful links

- [GH Actions builds in main](https://github.com/microsoft/vscode-jupyter/actions/workflows/build-test.yml?query=branch%3Amain)
- [Dealing with test flakiness wiki page](https://github.com/microsoft/vscode/wiki/Dealing-with-Test-Flakiness)