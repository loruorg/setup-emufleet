# setup-emufleet

A composite action: everything is in `action.yml`. `.github/workflows/test.yml` runs it on GitHub's runners with adb, Gradle and
Maestro, and once with little free disk.

- Test a change on the runners, not on this computer: the action needs Linux x64 with KVM.
- Never remove the Android SDK of the runner to make room. Gradle builds need it.
- The page of the action is /integrations/github-actions on emufleet.com. Change it with the inputs.

Release: when the tests on `main` pass, make a GitHub release `vX.Y.Z`, then move the branch `v1` forward:
`git push origin main:v1`. `v1` is a branch, so that it moves without a forced push.
