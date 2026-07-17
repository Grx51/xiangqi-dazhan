# 象棋大战

这是一个可以发布到公网的手机网页/PWA。别人用手机打开网址即可游玩，也可以在浏览器里添加到主屏幕。

## 文件

- `index.html`：游戏主体
- `manifest.webmanifest`：手机安装信息
- `service-worker.js`：离线缓存
- `icon.svg`：应用图标

## 发布方式

把这些文件上传到任意静态网站托管平台即可，例如 GitHub Pages、Netlify、Vercel、Cloudflare Pages，或自己的服务器。

发布后，把生成的网址发给别人。手机打开后，进度和记录会保存在各自手机的浏览器本地。

## 注意

直接双击 `index.html` 仍然可以玩，但“添加到主屏幕”和离线缓存通常需要通过 `https://` 网址访问。
