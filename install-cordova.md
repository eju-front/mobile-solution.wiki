## 安装指南

安装 Cordova

```bash
npm install -g cordova
```

创建 Cordova 工程

```bash
cordova create <projectName>
```

添加支持的平台，`<platformName>` 为支持的平台名，如`android`，`ios` 等

```bash
cordova platform add <platformName> --save
```

更新平台

```bash
cordova platform update <platformName> --save
```

运行工程

```bash
cordova run <platformName>
```

## 使用插件

添加插件

```bash
cordova plugin add <pluginName>
```

显示当前所有插件

```bash
cordova plugin ls
```

## 调试程序

Android

1. 打开 Chrome，在地址栏填入 [chrome://inspect/](chrome://inspect/)

iOS

1. 打开 Safari 的偏好设置 —> 选择 `高级` —> 确保 `在菜单栏中显示开发菜单` 一栏打上了勾
2. 在 `开发` 一栏选择对应的设备

## 相关文档

官方文档，包含官方插件的 API

[https://cordova.apache.org/docs/en/latest/](https://cordova.apache.org/docs/en/latest/)
