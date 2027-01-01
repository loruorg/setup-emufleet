# setup-emufleet

A composite action: everything is in `action.yml`. `.github/workflows/test.yml` runs it on GitHub's runners with adb, Maestro
and instrumented tests.

- EmuFleet has no emulators any more. Never add or offer one.
- Test a change on the runners: the action needs Linux x64, and installs a package of EmuFleet.
- The inputs of version 1 stay in `action.yml` so that a workflow that still has one fails with a text that helps. GitHub only warns
  about an input that an action does not have.
- The page of the action is /integrations/github-actions on emufleet.com. Change it with the inputs.

Release: when the tests on `main` pass, make a GitHub release `vX.Y.Z`, then move the branch `v2` forward:
`git push origin main:v2`. `v2` is a branch, so that it moves without a forced push. `v1` stays where it is, with EmuFleet 0.3.1.
