# mana-rage · 法力出气室

基于万智牌的**拆牌发泄沙盒**。单文件 HTML 内核 + 自研轻量引擎，默认构建**移动端（Android APK）+ 智能硬件输入（戒指/手杖）**。

## 用途 / Target

- **移动端**：Capacitor 打包 Android APK（`android/`）
- **智能硬件**：戒指（DeviceOrientation）与手杖（DeviceMotion）映射游戏/格斗动作
- **桌面兜底**：双击 `index.html` 即可玩（单文件、零依赖、离线）

## 命令

- 运行 / 调试：浏览器打开 `index.html`（加 `?selftest=1` 看引擎单测面板）
- 引擎单测：`npm test`（node --test，从 `index.html` 抽 `<script>` 跑 CORE）
- 出网页产物：`npm run build`（复制到 `www/index.html`）
- 出 APK：`./build.sh`（等价 `npm install && npx cap add android && npx cap sync && (cd android && ./gradlew assembleDebug)`）
  - 需要 Android SDK（`ANDROID_HOME`）与 JDK 17；产物：`android/app/build/outputs/apk/debug/app-debug.apk`
  - 本机已验证：JDK 17 `/opt/homebrew/Cellar/openjdk@17/…`，SDK `/opt/homebrew/share/android-commandlinetools`（platform 34 + build-tools 34），APK ≈ 3.7 MB，含 `assets/public/index.html`
