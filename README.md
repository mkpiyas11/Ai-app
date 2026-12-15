name: Build Android APK
on:
  push:
    branches: [ main, master ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Setup Capacitor Project
        run: |
          if [ ! -f package.json ]; then
            npm init -y
            npm install @capacitor/core @capacitor/cli @capacitor/android
            npx cap init "PIYAS AI" "com.piyas.ai" --web-dir=www
          else
            npm install
          fi
          if [ ! -d android ]; then
            npx cap add android
          fi
          npx cap sync android
      - name: Ensure Mic & Camera Permissions
        run: |
          MANIFEST="android/app/src/main/AndroidManifest.xml"
          if [ -f "$MANIFEST" ]; then
            grep -q "RECORD_AUDIO" "$MANIFEST" || sed -i 's/<application/<uses-permission android:name="android.permission.RECORD_AUDIO" \/>\n    <application/' "$MANIFEST"
            grep -q "CAMERA" "$MANIFEST" || sed -i 's/<application/<uses-permission android:name="android.permission.CAMERA" \/>\n    <application/' "$MANIFEST"
          fi
      - name: Build Debug APK
        run: |
          cd android
          chmod +x gradlew
          ./gradlew assembleDebug
      - name: Upload APK Artifact
        uses: actions/upload-artifact@v4
        with:
          name: app-debug-apk
          path: android/app/build/outputs/apk/debug/app-debug.apk
          
