# Alisa's Maths Heat: home-screen app with family sync

This folder is the whole app. You put it online once (free, on GitHub Pages) and add it to each iPhone's Home Screen. Progress syncs between phones through a free Firebase database.

Allow about 15 minutes. Do part A on a computer, then part B on a computer, then part C on each phone.

## A. Firebase (the sync database), about 7 minutes

1. Go to https://console.firebase.google.com and sign in with your Google account.
2. Click **Create a project**. Name it `alisa-maths`. Turn **Google Analytics** off. Click **Create project**, then **Continue**.
3. In the left menu open **Build → Authentication**, click **Get started**, choose **Anonymous**, switch it on and click **Save**.
   (Each phone signs in invisibly. Nobody needs a password.)
4. Open **Build → Firestore Database** and click **Create database**.
   - Location: **asia-southeast1 (Singapore)**.
   - Choose **Start in production mode**, then **Create**.
5. In Firestore, open the **Rules** tab. Delete everything there, paste in the whole of the `firestore.rules` file from this folder, and click **Publish**.
6. Click the gear icon next to **Project Overview** → **Project settings**. Under **Your apps**, click the web icon **</>**.
   Nickname: `Maths Heat`. Leave "Firebase Hosting" unticked. Click **Register app**.
   You will see a block that starts `const firebaseConfig = {`. Copy everything from `{` to `}`.
7. Open `config.js` in this folder (TextEdit is fine) and replace `null` with what you copied, so it reads:

   ```
   window.FIREBASE_CONFIG = {
     apiKey: "…",
     authDomain: "alisa-maths….firebaseapp.com",
     projectId: "alisa-maths…",
     storageBucket: "…",
     messagingSenderId: "…",
     appId: "…"
   };
   ```

   Save the file. (Or paste the block to Claude and it will do this for you.)

These settings are designed to be public. The rules from step 5 control access: a phone can only open a family's progress if it knows that family's 20-character code, and nobody can list or delete families.

## B. GitHub Pages (the web address), about 5 minutes

1. Go to https://github.com and sign up for a free account (or sign in). Your username will be part of the address.
2. Click **+** (top right) → **New repository**. Name: `maths-heat`. Choose **Public**. Click **Create repository**.
3. On the new empty repository page, click **uploading an existing file**. Drag in **everything in this folder**. Click **Commit changes**.
4. Open the repository's **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder **/ (root)**, then **Save**.
5. Wait about a minute and refresh. The page shows your address, for example `https://yourname.github.io/maths-heat/`.
6. Back in Firebase: **Authentication → Settings → Authorized domains → Add domain**, and add `yourname.github.io`.

## C. On each iPhone, about 1 minute each

1. Open the address in **Safari**. Tap the **Share** button → **Add to Home Screen** → **Add**.
2. Open **Maths Heat** from the Home Screen icon. Always use the icon, not Safari: the icon has its own saved progress.
3. **First phone:** tap **My progress** → **Start family sync** → **Copy code**, and send the code to the other phone (for example by WhatsApp).
4. **Other phones:** open the app from the icon, tap **My progress**, paste the code into **Family code**, and tap **Join**.

A coloured dot next to the stars shows sync status: green means up to date, orange means offline (it catches up when back online), and red means a problem.

## Good to know

- **Offline:** after the first open, the app works without internet. Practice done offline syncs the next time the phone is online, and work from two phones is merged rather than overwritten.
- **Start fresh** (in My progress) clears progress on every synced phone.
- **Updating the app:** upload the changed files to the same GitHub repository (Add file → Upload files). Phones pick up the new version next time they open the app online.
- **Cost:** Firebase's free plan allows tens of thousands of syncs a day. This app uses a handful, so no billing account is needed.
- **What is stored online:** only quiz scores, stars, topic tallies and practice dates. No names, emails or photos.
