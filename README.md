# 圣诞树网页 · GitHub Pages 版

由原始单文件 `chen.html` 拆分而来，保留画面、交互、礼物盒二维码、手势识别与离线可用能力。
仓库内所有文件均为文本，单个文件最大约 4 MB（远小于 25 MB 上限），可直接托管在 GitHub Pages。

## 文件结构

```
github-pages/
├── index.html                        约 1.07 MB   页面本体（已移除内嵌模型）
├── .nojekyll                         0 KB         让 Pages 按静态文件原样发布
├── README.md                         本说明
└── generated/
    ├── gesture-assets.js             约 0.6 KB    手势资源分片清单
    └── gesture-assets-01.js … -14.js 约 0.18–4.00 MB   手势识别资源分片（Base64 文本）
```

## 拆分说明

原 `chen.html` 中 `<script id="hand-files">` 以 Base64 内嵌了 6 个 MediaPipe 手势识别资源，
单行约 36.6 MB，是唯一超过 25 MB 的部分。现在这些资源被解码后重新切片，写入 `generated/` 下的
14 个纯文本 JS 分片：

- 点击「开启摄像头」时，页面按 `generated/gesture-assets.js` 清单依次加载分片；
- 分片合并还原为 `window.noelHandFiles`，原识别逻辑在工作线程 / 兼容模式中均可使用；
- 通过 `https://` 托管和直接双击 `index.html`（`file://`）打开共用同一加载路径，无需额外依赖；
- 页面其余内容（Three.js 场景、二维码生成器等，合计约 1 MB）仍内联在 `index.html`，未作改动；
- 原始 `chen.html` 未修改，保留在上一级目录。

## 首次使用

访问页面后可通过左侧「手势控制」面板开启摄像头；首次开启会下载约 36 MB 的分片资源，之后由浏览器缓存。
摄像头与手势识别依赖安全上下文，需通过 `https://` 访问（GitHub Pages 默认提供 HTTPS）。
