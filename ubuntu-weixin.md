#ubuntu上使用微信客户端


git clone https://github.com/geeeeeeeeek/electronic-wechat.git

应用特性

Electronic WeChat v.s. Mac 官方微信客户端

来自网页版微信的更现代的界面和更完备的功能

拖入图片、文件即可发送

阻止其他人撤回消息

没有原生客户端万年不修复的bug

Electronic WeChat v.s. 网页版微信客户端

能够显示贴纸消息

原生应用的体验，独立于浏览器

OS X中的dock未读消息计数和消息通知

直接打开微信重定向的链接 (如 taobao.com)

Electronic WeChat v.s. Linux 官方微信客户端

好吧，首先你需要有一个官方客户端

如何使用

在下载和运行这个项目之前，你需要在电脑上安装Git和Node.js (来自npm)。在命令行中输入:

# 下载仓库
```git clone https://github.com/geeeeeeeeek/electronic-wechat.git```

# 进入仓库

```cd electronic-wechat```

# 安装依赖, 运行应用

```npm install && npm start```

根据你的平台打包应用:

```npm run build:osx```

```npm run build:linux```

```npm run build:win```

# 在桌面创建快捷图标
```
[Desktop Entry]
Name=weixin
Name[zh_CN]=微信
//图标
Icon=/home/tpx/weixin/electronic-wechat/assets/icon.png 
//运行的脚本
Exec=/home/tpx/weixin/electronic-wechat/dist/electronic-wechat-linux-x64/electronic-wechat 
StartupNotify=true
Terminal=false
Type=Application
Categories=Network;InstantMessaging;Wine-Programs-Accessories;
```