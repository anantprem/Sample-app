# 🐦 Flutter Sample App — GitHub Actions APK Builder

A sample Flutter app pre-configured to automatically build **Debug + Release APKs** using GitHub Actions — no local Android SDK needed!

---

## 🚀 Quick Start: Push & Get Your APK in 5 Steps

### Step 1 — Create a GitHub Repository
1. Go to [github.com](https://github.com) → **New repository**
2. Name it `flutter-sample-app` → Click **Create repository**

### Step 2 — Push this project
```bash
cd flutter_sample_app
git init
git add .
git commit -m "Initial Flutter app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/flutter-sample-app.git
git push -u origin main
```

### Step 3 — Watch the build
1. Go to your repo on GitHub
2. Click the **Actions** tab
3. You'll see **Flutter APK Build (Debug + Release)** running ⚙️

### Step 4 — Download your APK
1. Click on the completed workflow run
2. Scroll down to **Artifacts**
3. Download `debug-apk` or `release-apk` ✅

### Step 5 — Install on Android
- Enable **Install from unknown sources** on your Android device
- Transfer and install the `.apk` file

---

## 🔑 Optional: Sign Your Release APK

For a properly signed release APK, add these **GitHub Secrets**:

Go to: **Repo → Settings → Secrets → Actions → New secret**

| Secret Name       | Value                                      |
|-------------------|--------------------------------------------|
| `KEYSTORE_BASE64` | Base64-encoded `.jks` keystore file        |
| `KEY_ALIAS`       | Your key alias                             |
| `KEY_PASSWORD`    | Your key password                          |
| `STORE_PASSWORD`  | Your keystore password                     |

**To generate a keystore:**
```bash
keytool -genkey -v -keystore my-release-key.jks \
  -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

**To encode it as Base64:**
```bash
base64 -i my-release-key.jks | pbcopy   # macOS
base64 my-release-key.jks               # Linux
```

Then uncomment **OPTION A** in `.github/workflows/build_apk.yml`.

---

## 🏷️ Auto-Release on Version Tag

Push a version tag to automatically create a **GitHub Release** with both APKs attached:

```bash
git tag v1.0.0
git push origin v1.0.0
```

---

## 📁 Project Structure

```
flutter_sample_app/
├── lib/
│   └── main.dart                    # App source code
├── android/
│   ├── app/
│   │   ├── build.gradle             # App-level Gradle config
│   │   └── src/main/
│   │       ├── AndroidManifest.xml
│   │       └── kotlin/.../MainActivity.kt
│   └── build.gradle                 # Root Gradle config
├── .github/
│   └── workflows/
│       └── build_apk.yml            # ⭐ GitHub Actions workflow
├── pubspec.yaml                     # Flutter dependencies
└── README.md
```

---

## 🛠️ Customization

- **Change Flutter version**: Edit `flutter-version` in `build_apk.yml`
- **Change app ID**: Edit `applicationId` in `android/app/build.gradle`
- **Add packages**: Edit `pubspec.yaml` → `dependencies`
- **Trigger manually**: Go to Actions → Select workflow → **Run workflow**
