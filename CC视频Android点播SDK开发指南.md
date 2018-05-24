# 1.概述
CC视频Android SDK是基于Android API实现的类库，支持Android2.3及以上版本，开发者可通过此SDK对接CC视频云服务平台，进行播放、上传和下载操作。
## 1.1 功能特性
|           功能                             | 描述       |
| :--------------------------------------- | :------- |
| 视频播放  | 支持视频播放和本地播放 |
| 移动端广告  | 支持添加视频前贴广告和暂停广告 |
| 播放统计  | 支持用户自定义参数实现播放的统计 |
| 视频打点  | 支持用户自定义视频打点功能的回调 |
| 视频问答  | 支持用户自定义视频问答功能的回调 |
| 视频字幕  | 支持从服务器获取字幕资源并显示 |
| 视频上传  | 支持断点续传视频信息和视频文件 |
| 视频下载  | 支持断点续传下载视频 |
| 音频播放  | 支持音频在线播放和本地播放 |
| 音频下载  | 支持音频下载 |

## 1.2 阅读对象

本文档为技术文档，需要阅读者：
* 具备基本的Android开发能力
* 准备接入CC视频的点播SDK功能
* 对CC点播产品使用方法有基础的了解，[使用帮助地址](http://doc.bokecc.com/vod/nav/)。

# 2.开发准备

## 2.1 开发环境
* Android Studio : Android 开发IDE
* Android SDK : Android 官方SDK

## 2.2 混淆配置
 CCSDK.jar已经过混淆处理，如果需要对应用进行混淆编译，请在混淆的配置文件中加入以下代码，以避免SDK被二次混淆编译：
```
-dontwarn com.bokecc.sdk.mobile.**
-keep public class com.bokecc.sdk.mobile.**{*;}
-keep public interface com.bokecc.sdk.mobile.**{*;}
```

# 3.快速集成

首先，需要下载最新版本的SDK，下载地址为：[CCVideo/VOD_Android_SDK](https://github.com/CCVideo/VOD_Android_SDK)

## 3.1 导入jar

将CCSDK.jar添加到Android项目中，并配置当前项目可正确的引用此类库

## 3.2 配置项目的网络权限和文件读写权限：

```
<!-- 用于网络通信 -->
<uses-permission android:name="android.permission.INTERNET" />
<!-- 用于存储已下载文件 -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

## 3.3视频播放

SDK视频播放由DWMediaPlayer类实现，DWMediaPlayer继承了Android的媒体播放器MediaPlayer类，并重载其prepare()和prepareAsync()方法。使用DWMediaPlayer既可播放CC视频云服务平台下的视频（以下简称在线播放），也可播放本地视频。

### 3.3.1在线播放

使用SDK的在线播放功能时，仅需设置视频ID、账户ID、API KEY及Context（上下文信息）即可播放云端视频。具体实现方式如下：

```
String videoId ="123456"; 
Context context = getApplicationContext();
DWMediaPlayer player = new DWMediaPlayer();
// 设置视频播放信息
player.setVideoPlayInfo(videoId, "USERID", "API_KEY", context);
player.prepareAsync();
```

当播放器准备播放完成后，调用start()方法开始播放视频。同时，DWMediaPlayer提供了getVideoStatusInfo（获取视频状态），getVideoTitle（获取视频标题）等方法，开发者可根据需要在应用中展示相应的信息。

### 3.3.2在线播放








