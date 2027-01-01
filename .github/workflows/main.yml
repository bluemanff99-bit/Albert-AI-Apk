name: Build APK
on: [push, workflow_dispatch]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v5
        with:
          gradle-version: '8.9'
      - name: Find project (unzips if only a ZIP was uploaded)
        run: |
          if [ ! -f settings.gradle ]; then
            zip="Withlogin.zip"
            if [ -n "$zip" ]; then unzip -q -o "$zip" -d _zip; fi
          fi
          dir=$(find . -name settings.gradle -printf '%h\n' | head -n 1)
          if [ -z "$dir" ]; then echo "::error::settings.gradle not found"; exit 1; fi
          echo "PROJECT_DIR=$dir" >> "$GITHUB_ENV"
      - name: Build APK
        env:
          GOOGLE_WEB_CLIENT_ID: ${{ vars.GOOGLE_WEB_CLIENT_ID }}
        run: gradle -p "$PROJECT_DIR" assembleDebug
      - uses: actions/upload-artifact@v7
        with:
          name: Albert-AI-APK
          path: ${{ env.PROJECT_DIR }}/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
          
