# Set up EmuFleet

Starts an Android emulator in a GitHub Actions job. The device is ready for `adb`, Appium, pytest, Maestro and Gradle tests in
the next steps.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: loruorg/setup-emufleet@v1
        with:
          accept-android-licenses: true
      - run: adb install app/build/outputs/apk/debug/app-debug.apk
      - run: adb shell am start -n com.example.app/.MainActivity
```

The action installs [EmuFleet](https://emufleet.com), a free, open-source app that downloads Google's Android emulator and runs
it without Android Studio. `accept-android-licenses: true` says that you accept
[Google's Android SDK license](https://developer.android.com/studio/terms).

## Inputs

| Input | Default | |
| --- | --- | --- |
| `accept-android-licenses` | required | `true` when you accept Google's license |
| `image` | the newest stable Android | The id of a system image, such as `system-images;android-35;google_apis;x86_64`. [All images](https://emufleet.com/android-emulator-system-images) |
| `version` | `0.3.1` | The version of EmuFleet. 0.3.1 is the last one with emulators. [Version 2](https://github.com/loruorg/setup-emufleet) of this action runs an app without one |
| `boot-timeout` | `300` | The seconds to wait for Android |
| `disable-animations` | `true` | Turns the animations of Android off |
| `free-disk-space` | `true` | Makes room on a GitHub-hosted runner with less than 14 GB free. It removes CodeQL, Haskell, Swift and .NET, one after the other, until there is enough |

The action also hides the dialogs of Android for an app that crashes or does not respond, so that they do not cover the app
under test. The crash is still in the log.

The outputs `device` and `serial` have the name of the device in EmuFleet and its adb serial.

## Test tools

`adb` is on the PATH, and `ANDROID_ADB_SERVER_PORT` and `ANDROID_SERIAL` point it at the device.

```yaml
      # Maestro
      - run: maestro test flow.yaml
      # Gradle
      - run: ./gradlew connectedCheck
      # pytest, with the pytest-emufleet plugin
      - run: pytest --emufleet-device "${{ steps.android.outputs.device }}"
```

For the last line, give the step of this action the `id: android`. The [pytest](https://emufleet.com/integrations/pytest) and
[Appium](https://emufleet.com/integrations/appium) plugins load a checkpoint of the device before each test.

`emufleet call` runs each [tool of EmuFleet](https://emufleet.com/docs/tools), for example to take a screenshot or to set the
battery, the network or the location:

```yaml
      - run: emufleet call set_location '{"device_id":"${{ steps.android.outputs.device }}","latitude":48.8584,"longitude":2.2945}'
```

## Runners

The emulator needs Linux x64 with KVM, and about 14 GB of free disk. `ubuntu-latest` has both. The macOS runners on Apple silicon cannot run it.

Guide: [emufleet.com/integrations/github-actions](https://emufleet.com/integrations/github-actions). MIT license. EmuFleet is not
affiliated with Google.
