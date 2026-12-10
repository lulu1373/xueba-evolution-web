# 学霸的进化流水线

固定网页地址：[打开学霸的进化流水线](https://lulu1373.github.io/xueba-evolution-web/)

本仓库仅发布前端生产构建；完整源码保存在私有仓库，数据库、账号凭据和学生作业数据不在此仓库。

GitHub Pages 托管静态前端，不能运行 Python API、数据库或 OCR 服务。前端请求指向 `https://agent.wuhanjiankuai.com/xueba-api/v1`。API 使用现有固定 HTTPS 域名的独立路径，连接同一套学霸后端与数据库；不依赖临时隧道。

构建方式（在私有源码仓库的 frontend 目录执行）：

```bash
VITE_API_BASE_URL=https://agent.wuhanjiankuai.com/xueba-api/v1 npm run build -- --base=/xueba-evolution-web/
```

之后将 `dist/` 的内容更新到本仓库，并保留 `.nojekyll`。Pages 发布来源为 `main` 分支根目录。
