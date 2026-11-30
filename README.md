# Christmas Tree v17.6 🎄

单文件 HTML 圣诞树（Three.js / MediaPipe 通过 CDN 加载，页面逻辑全部内联）。

**在线预览（GitHub Pages）：<https://shellie-mei.github.io/christmas-tree-v17.6/>**

本地使用：直接用浏览器打开 `index.html` 即可。

## 共享相册

打开页面即可看到所有人上传的照片，点「+ 上传照片」会把照片（自动压缩到 1024px JPEG，约 200-400KB）传到云端相册，所有打开页面的人会在 **25 秒内自动同步**看到，无需登录。

- 存储：Supabase Storage（免费额度 1GB，约可存数千张）
- 权限：匿名只读 + 只能上传图片后缀（单张 ≤ 1.5MB），不能删除他人照片；删除需在 Supabase 控制台操作
- 上传体验建议：总量控制在几十张内最流畅（每张照片是一块 3D 贴图，多了占显存）

## 共享背景音乐

「♫ 背景音乐」上传的 MP3（≤ 12MB）同样传到云端，所有页面自动接上**最新上传的一首**循环播放。浏览器 autoplay 限制下，音乐会在访客第一次点击页面时响起；换歌就是再传一首新的（旧的留在云端不影响，可在控制台清理）。

源自社区流传的 christmas-tree-v17.6，源码参考 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6)。共享相册功能由 Claude Code 添加。
