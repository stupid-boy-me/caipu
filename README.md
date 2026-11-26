# 家常菜谱(caipu)

本仓库托管「家常菜谱」Android 应用的 **debug 版 APK**,供直接下载安装。

## 下载

- **家常菜谱 v1.0**: [家常菜谱-debug.apk](https://github.com/stupid-boy-me/caipu/releases/download/v1.0/caipu-debug.apk)(约 25 MB)
- 全部版本:[Releases 页面](https://github.com/stupid-boy-me/caipu/releases)

> 说明:GitHub 会自动去除下载链接文件名中的非 ASCII 字符,因此下载保存的文件名为 `caipu-debug.apk`,Release 页面中的显示名仍为「家常菜谱-debug.apk」,内容为同一个 APK 文件,下载后可自行重命名为 `家常菜谱-debug.apk`。

## 系统要求

- **Android 8.0(API 26)及以上**

## 安装方法

### 方法一:手机直接安装(sideload)

1. 在手机浏览器中点击上方链接,下载 APK;
2. 下载完成后点击该文件进行安装;
3. 若系统提示「未知来源」或「不允许安装未知应用」,请前往 **设置 → 安全/隐私 → 安装未知应用**,允许你的浏览器或文件管理器安装未知应用,然后返回继续安装即可。

### 方法二:电脑 adb 安装

```bash
adb install caipu-debug.apk
```

## 注意事项

- 本 APK 使用 **debug 调试签名**,安装时系统可能弹出签名/安全性警告,属正常现象,请选择「仍然安装」或「继续」;
- 如后续安装正式签名版本,需先卸载本 debug 版本再安装。
