# Final Pass

Installers for **Final Pass**, GrayMeta's apps for checking and delivering finished video: Final Pass DCP and the apps that follow it.

This repository holds **releases only**: the signed installers and nothing else. The source code is not here.

## Download

Open [Releases](../../releases) and pick the newest release for your app. Each release has:

- **`FinalPassDCP-1.0.<build>-arm64.dmg`**: the standard build.
- **`FinalPassDCP-1.0.<build>-agent-arm64.dmg`**: the diagnostic build, only if GrayMeta asked you to use it.

Requirements: a Mac with Apple silicon, running macOS 15 or later.

To install, open the disk image and drag the app to **Applications**.

## Updates

Once installed, Final Pass checks for updates by itself and offers to install them. You can also choose **Final Pass DCP › Check for Updates…** at any time. Updates download from this page, and the app checks each one before installing it:
- GrayMeta's signature must be on the update information and on the download;
- the new app must be signed by GrayMeta and notarized by Apple.

## Checking a download yourself

Every installer is signed by **GrayMeta Inc** (Apple team `2VF8L2796A`) and notarized by Apple. Releases cannot be changed once published.

To check a disk image in Terminal:

```bash
spctl -a -t open --context context:primary-signature -vv FinalPassDCP-1.0.<build>-arm64.dmg
```

It should answer `accepted` and `source=Notarized Developer ID`.

## License

The apps are proprietary software from GrayMeta, Inc. Their license agreement is inside each app. Downloading an installer does not grant a license; a license key is needed to use the app.

## Questions and problems

Contact GrayMeta. In the app, **Help › Report a Problem…** gathers what we need to help.
