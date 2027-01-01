# Set up EmuFleet

Runs an Android app in a GitHub Actions job without an emulator, on a phone that the job chooses, such as a Google Pixel 8, a Galaxy
S24 or a Xiaomi 14. The next steps use it with `adb`, Appium, pytest or Maestro.

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: ./gradlew assembleDebug
      - uses: loruorg/setup-emufleet@v2
        with:
          accept-android-licenses: true
          app: app/build/outputs/apk/debug/app-debug.apk
          phone: samsung-galaxy-s24
          country: DE
      - run: ./gradlew connectedCheck
```

The action installs [EmuFleet](https://emufleet.com), a free, open-source app that runs Android apps as programs of the computer. It
downloads the Android files from Google, about 700 MB. `accept-android-licenses: true` says that you accept
[Google's Android SDK license](https://developer.android.com/studio/terms).

## Inputs

| Input | Default | |
| --- | --- | --- |
| `accept-android-licenses` | required | `true` when you accept Google's license |
| `app` | none | The path of an APK, APKS, XAPK or APKM file that opens on the phone. Without it, the action makes only the phone |
| `phone` | `google-pixel-8` | The model. `emufleet call list_phone_models` prints all of them |
| `country` | `US` | Two letters. The phone gets a SIM, a language, a time zone and a place of this country |
| `version` | `latest` | The version of EmuFleet, 0.4.0 or later |

## Outputs

| Output | |
| --- | --- |
| `phone` | The name of the phone in EmuFleet |
| `app` | The id of the app in EmuFleet, for `emufleet call` |
| `serial` | The address of the app for `adb`, such as `127.0.0.1:47500` |

## Test tools

`adb` is on the PATH, and `ANDROID_SERIAL` points it at the app. For `adb`, each open app is a device of its own.

```yaml
      # Instrumented tests with Gradle
      - run: ./gradlew connectedCheck
      # Maestro
      - run: maestro test flow.yaml
      # pytest, with the pytest-emufleet plugin
      - run: pytest --emufleet-app app/build/outputs/apk/debug/app-debug.apk
```

The plugins for [pytest](https://emufleet.com/integrations/pytest) and [Appium](https://emufleet.com/integrations/appium) open the app
themselves and can make a new phone for each test. With them, leave `app` out.

`emufleet call` runs each [tool of EmuFleet](https://emufleet.com/docs/tools), for example to change the place and the battery of the
phone, or to take a screenshot:

```yaml
      - run: emufleet call update_phone '{"phone_id":"${{ steps.android.outputs.phone }}","device":{"place":{"latitude":48.8584,"longitude":2.2945},"battery":{"percent":5}}}'
      - run: emufleet call screenshot_computer_app '{"app_id":"${{ steps.android.outputs.app }}"}'
```

For the outputs, give the step of this action the `id: android`.

## From version 1

Version 1 started an Android emulator. EmuFleet has none any more, and `loruorg/setup-emufleet@v1` still uses EmuFleet 0.3.1.

- Give your APK as `app` in place of `adb install`.
- Take out `image`, `boot-timeout`, `disable-animations` and `free-disk-space`. The action stops when one of them is there.
- The output `device` is now `phone`, and `serial` is the address of the app.

## Limits

The runner must be Linux x64, such as `ubuntu-latest`. It needs no KVM. The system is Android 14. Apps that need Google Play
services, Google's device check or a proof from a hardware key do not run.

Guide: [emufleet.com/integrations/github-actions](https://emufleet.com/integrations/github-actions). MIT license. EmuFleet is not
affiliated with Google.
