# 说人话｜GitHub Pages 公开演示版

这是一个纯静态网页，不需要 ChatGPT 账号、服务器、API Key 或安装环境。质检规则直接在访客浏览器中运行，输入文本不会上传。

## 上传到 GitHub

1. 在 GitHub 新建一个公开仓库，例如 `shuorenhua-demo`。
2. 将本文件夹中的 `index.html`、`style.css`、`app.js` 上传到仓库根目录。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 中选择 **Deploy from a branch**。
5. Branch 选择 `main`，文件夹选择 `/ (root)`，点击 **Save**。
6. 等待约 1—3 分钟，GitHub 会生成公开链接。

## 面试展示说明

公开版本是规则演示，用于展示产品流程与交互设计；本地研发版本接入真实大模型 API。不要将学校 API Key 上传到 GitHub。
