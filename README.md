# 睡眠星星（SleepOnly）

OPPO Watch X3 Mini 上的「睡眠星星」手表应用安装包，仅作参考用（不含源码）。

## 文件

- `sleeponly-watch.apk` — 从手表已安装应用中拉取的 APK

## 包信息

| 项 | 值 |
|---|---|
| 应用名 | 睡眠星星 |
| 包名 | `local.sleeponly.watch` |
| versionName | `0.32.0-jar-awake` |
| versionCode | 32 |
| minSdk / targetSdk | 27 / 30 |
| 原生架构 | armeabi-v7a |
| 大小 | 11,783,520 字节 |
| SHA-256 | `f1e026c93c1415cca13627214ad93492c68289bde19a285149d470abce31a143` |

## 权限

- `android.permission.WAKE_LOCK`
- `android.permission.VIBRATE`
- `android.permission.FOREGROUND_SERVICE`
- `android.permission.RECEIVE_BOOT_COMPLETED`

## 安装到手表

手表开启 USB 调试并连上电脑后：

```bash
adb install -r sleeponly-watch.apk
```
