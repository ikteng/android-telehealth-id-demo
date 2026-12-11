# Android Kotlin project: Telemedicine Patient Identity Verification with the FaceOnLive SDK

## Where this fits

Before a consultation the clinician needs confidence that the patient is who they say they are. Keep patient images out of logs and limit who can read the result.

Confirm a patient is the person they claim to be before a virtual consultation starts.

This repository shows one way to add telemedicine patient identity verification to a Android (Kotlin) project with FaceOnLive.

## Getting started

1. Download the SDK files from [Face-Recognition-SDK-Android releases](https://github.com/FaceOnLive/Face-Recognition-SDK-Android/releases).
2. Request a license key from [FaceOnLive](https://solutions.faceonlive.si) and keep it out of source control.
3. Add the SDK following the integration guide in [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
4. Open the project in Android Studio and run it on a test device.

Tip: Keep the AAR in the `libs/` folder so the SDK stays separate from your own code.

## Key features

- Patient identity check before video visits
- Matching against the ID document or insurance card
- Protecting patient records from impersonation
- Built on the [FaceOnLive SDK](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), written in Kotlin
- Includes starter Kotlin source files for the app

## What you need

- Android Studio, current stable release
- An Android phone with a front camera
- The FaceOnLive Android AAR from its release page

## See also

- [Face Recognition SDK](https://solutions.faceonlive.si)
- [Face Liveness Detection SDK](https://solutions.faceonlive.si)
- [ID Card and Passport Recognition SDK](https://solutions.faceonlive.si)

## What's inside

```
android-telehealth-id-demo/
├── README.md
├── .gitignore
├── app/build.gradle.kts
├── app/src/main/AndroidManifest.xml
└── app/src/main/java/com/example/app/MainActivity.kt
```

## Security and privacy

- Never commit license keys, secrets or customer images.
- Test liveness and matching with consented test data only.

## Questions

Open a discussion for questions about this sample. Engine behaviour is covered in the [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android docs.
