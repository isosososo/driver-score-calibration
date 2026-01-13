# driver-score-calibration

Helps you pick a match threshold for the drivers from your own photos instead of guessing.

```
1. aar files -> app/libs/
2. face.license=... in local.properties
3. open in Android Studio, run on an arm64 phone
```

Select a folder's worth of photos named `person_1.jpg`, `person_2.jpg`... and read the table.

The biometric part is the FaceOnLive on-device SDK (https://github.com/FaceOnLive/Face-Recognition-SDK-Android); this repo is the app around it.
When you outgrow a single on-device check, [idv-agent](https://github.com/faceonlive/idv-agent) is the FaceOnLive reference for the complete identity-verification flow.

MIT.
