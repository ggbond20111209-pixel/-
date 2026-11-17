# 听音识谱

单文件网页 `index.html`：用麦克风听音（YIN 算法），屏幕显示音名（默认中央C = C-1）、唱名、简谱。

## 部署

每次修改 `index.html` 后，都要部署到用户的 Cloudflare：
- 用 Cloudflare API 连接器，把 `index.html` 原样内嵌进 Worker 脚本 `tingyin`（ES module，返回 `text/html; charset=utf-8`），并开启 workers.dev 子域名。
- 线上地址：https://tingyin.ggbondaishipin.asia （自定义域名，国内可访问；备用 https://tingyin.chaoxinvhai.workers.dev ）
- 部署后用 API 取回脚本内容，和本地文件比 SHA-256，确认一致。
