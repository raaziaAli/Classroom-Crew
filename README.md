# Classroom Crews: from this folder to the App Store

This folder is a ready-made iPhone and iPad app project. The app itself is in `www/` and the Xcode project is in `ios/`. It runs fully offline: no accounts, no servers, no tracking. Every class is saved only on the device it's used on.

The first time the app opens, it offers three choices: **Try the demo class** (16 example students with character avatars and symbols, constellation groups with role badges and table signs, partner history, projects, rubrics and self-ratings, with a Reset demo button and nothing saved), **Set up my own class**, or **Start from the sample class**.

## What you need

- A Mac with **Xcode 26 or newer** (free from the Mac App Store).
- **Node.js 24 or newer** (from nodejs.org), only for changing the app later. You don't need it to open, run or publish this version.
- An **Apple Developer Program** membership to publish (currently US$99 a year, at developer.apple.com/programs). You can test on your own iPhone with a free Apple ID before paying.

## Step 1. Open the project on your Mac

No Terminal is needed to open and run the app.

1. On the GitHub page, click the green **Code** button, then **Download ZIP**.
2. Double-click the downloaded zip in your Downloads folder to unzip it. You get a folder called **Classroom-Crew-main**.
3. Open Xcode. On the welcome window, click **Open Existing Project…** (or choose File, then Open).
4. Go to **Downloads, then Classroom-Crew-main, then ios, then App**, select **App.xcodeproj**, and click **Open**.
5. Wait a minute while Xcode prepares the project. The progress shows in the bar at the top of the window.

## Step 2. Try it in the simulator and on your phone

1. In Xcode's top bar, pick a simulator such as "iPhone 17" and press the Play button.
2. To run it on your own iPhone, plug it in, choose it in the same menu, and press Play. The first time, Xcode asks you to pick a **Team**. Choose your Apple ID under *Signing & Capabilities*.

## Step 3. Make the app yours

1. **App ID.** In `capacitor.config.json`, change `com.example.classroomcrews` to your own reverse-domain ID, such as `com.yourname.classroomcrews`. In Xcode, set the same value as the *Bundle Identifier* under *Signing & Capabilities*. Then run `npm install` and `npx cap sync ios` in Terminal from the project folder.
2. **Name.** The home-screen name is "Classroom Crews". To change it, edit `appName` in `capacitor.config.json` and *Display Name* in Xcode.
3. **Icon and splash.** These are already made from `assets/icon.png` and `assets/splash.png`. If you replace those images, run `npm run assets` to regenerate every size.
4. **Version.** In Xcode, under *General*, set *Version* (for example 1.0) and *Build* (1, 2, 3 and so on for each upload).

## Step 4. Create the app in App Store Connect

1. Go to appstoreconnect.apple.com, choose **Apps**, then **+**, then **New App**.
2. Pick iOS, enter the name, choose your Bundle ID from Step 3, and set a SKU such as `classroomcrews1`.
3. Fill in the listing: a description, keywords, a support web page (a simple page is fine) and a privacy policy web page. The privacy policy can say that the app collects no data and that everything stays on the device.
4. **App Privacy.** Choose **Data Not Collected**. That is true for this build.
5. **Screenshots.** Take them in the simulator with File, then Save Screen. The demo class makes good screenshots. You need iPhone 6.9" screenshots, plus iPad 13" ones if you keep iPad support.
6. **Age rating and category.** Choose *Education*. If you want it in the **Kids** category, read Apple's Kids rules first. The app already has no ads, no third-party analytics and no links out, which those rules require.

## Step 5. Upload and submit

1. In Xcode, set the device menu to **Any iOS Device (arm64)**.
2. Choose **Product**, then **Archive**. When it finishes, the Organizer window opens.
3. Click **Distribute App**, then **App Store Connect**, then **Upload**.
4. After about 15 to 30 minutes, the build appears in App Store Connect under **TestFlight**. You can send it to other teachers through TestFlight before release.
5. On the app's version page, select the build and click **Add for Review**, then **Submit**. Apple's review usually takes one to three days.

**Note for the reviewer:** in *App Review Information*, write: "No sign-in is needed. Tap Try the demo class. Teacher PIN 1234, student PIN 1111."

## Updating the app later

1. Edit `www/index.html`. It's the whole app in one file.
2. In Terminal, from the project folder, run `npm install` once (it needs Node.js 24 or newer), then `npx cap sync ios`. This copies your change into the iOS project.
3. In Xcode, raise the *Build* number, archive, and upload again (Step 5).

## Good to know

- **Data lives on one device.** Each iPad or phone keeps its own class. To move a class or keep a copy, use **Settings, then Privacy and backup, then Copy backup** and paste the backup somewhere safe. On the other device, use **Restore a backup**.
- **Android.** The same project can become an Android app with `npm install @capacitor/android` and `npx cap add android`. That needs Android Studio and a Google Play developer account.
- **Shared classes across devices.** For students to sign in on their own devices and see the same class, the app would need an online backend and accounts. That goes against the offline, no-accounts design, so it would be a deliberate next step.
