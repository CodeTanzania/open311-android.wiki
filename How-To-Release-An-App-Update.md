If you are looking at this wiki, you should have already:
- Created a Play Store Account
- Generated a signing certificate.

# How to Push an App Update:

When you are ready to publish an app or an app update to the Google Play Store, you will need to generate a signed APK to upload. To do so:

## Prepare the Code.
When you have tested everything in debug mode and are ready to do a release:
- In the `app/build.gradle` file:
  - Increment the `versionCode`. This is used internally by `Google Play`. Upload will fail if it is not incremented.
  - Increment the `versionName`. This is displayed to the user on `Google Play`. A intro to versionName standards can be found [here](https://developer.android.com/studio/publish/versioning). In short: 
```
1.0.0
^
MAJOR version: when you make incompatible API changes

1.1.0
  ^
  MINOR version: when you add functionality in a backwards-compatible manner, and

1.1.1
    ^ 
    PATCH version: when you make backwards-compatible bug fixes.
```

## Generate an APK.

- In Android Studio, click `Build > Generate Signed APK`
- In the dialog: `Module` should be `app`. 
- Click `Next`
- In the second dialog: 
  - Click `Create New` or `Choose existing` keystore. You **must** use the same keystore **every** time you push an app update. 
  - Fill in the password and alias fields. 
- Click `Next`. 
- In the third dialog:
  - Note the `APK Destination Folder`. This is where the APK will be saved. 
  - `Build type` should be `release`
  - `Flavor` should be your company name, the same as your company `build.gradle` flavor. 
  - Make sure that the boxes next to `V1 (Jar Signature)` and `V2 (Full APK Signature)` are both checked. You will need both for the Google Play Store. 
- Click `Finish`. The APK should be generated in the place indicated by the `APK Destination Folder`. Android Studio also displays a link to the APK on initial generation. 

## Upload to Google Play


## Verify everything works as expected.

Please look at this Google Form. It lists the things that should be checked on every app update. I recommend printing a copy and having someone check off each thing. The first and third pages are directed towards developers, and the second page is for any non-technical app tester.

[Google Form](https://goo.gl/forms/Zx0u1klpFp0AhYqq1) 

