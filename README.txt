REP MASTER - Android project (the app is bundled inside, works offline)

ADDING YOUR OWN PICTURES (GitHub, works from a phone)
1. Open IMAGE-LIST.txt to see the exact file name for each exercise, for example incline-chest-press.jpg
2. On GitHub open your repository, then the docs folder, then the img folder.
3. Tap Add file > Upload files, choose your pictures, then tap Commit changes.
4. Open the Actions tab. A new "Build APK" run starts by itself. When it is green, open it and download "RepMaster-apk".
5. Unzip it and install app-debug.apk on your phone.
Exercises without a picture keep their drawn icon.

FIRST-TIME SETUP (needs a computer, one time)
1. Make a free account at github.com and create a new repository.
2. Unzip this file. In the repository tap Add file > Upload files and drag in everything inside the RepMaster folder (app, docs, gradle, build.gradle.kts, settings.gradle.kts, gradle.properties, README.txt, IMAGE-LIST.txt).
3. The hidden .github folder may not upload. If it is missing: Add file > Create new file, type  .github/workflows/build-apk.yml  as the name, paste the contents of that file from this zip, and commit.
4. Open the Actions tab, choose "Build APK", tap Run workflow, and download RepMaster-apk when it finishes.

OPTIONAL: a web version with the same pictures
Repository Settings > Pages > Deploy from a branch > main > /docs. Your app opens at https://YOURNAME.github.io/REPONAME/ and you can Add to Home screen.

OPTION: Android Studio on a computer
Open this folder in Android Studio, put pictures in app/src/main/assets/img, then Build > Build APK(s). The file is app/build/outputs/apk/debug/app-debug.apk
