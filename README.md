# Workers 部署（连 Git 用）

## 这个仓库怎么摆

```
仓库根/
├─ wrangler.jsonc      ← 关键：声明静态资源目录
├─ package.json
├─ .gitignore
└─ public/             ← 要对外的东西全放这里
   ├─ index.html
   ├─ 404.html
   ├─ _headers
   └─ assets/
      └─ logo-transparent.png
```

`public/` 之外的 `wrangler.jsonc`、`package.json`、`README` 都**不会**被当成网页公开。

## Cloudflare 面板里怎么填

Workers & Pages → Create → **Import a repository** → 选这个仓库，然后：

| 配置项 | 填什么 |
|---|---|
| Framework preset / 框架 | None |
| Build command / 构建命令 | 留空 |
| Deploy command / 部署命令 | `npx wrangler deploy` |
| 根目录（Root directory） | `/`（如果仓库里有这一项） |

看到 `No Wrangler configuration detected` 是因为仓库根没有 `wrangler.jsonc` —— 把这个文件提交上去，这句提示就消失了，Cloudflare 会按 `assets.directory` 找到 `public/`。

## 本地预览（可选）

```bash
npm install
npm run dev      # http://localhost:8787
npm run deploy   # 直接发到 workers.dev
```

## 为什么不建议用 Workers 放静态站

- Workers 是「函数运行时 + 静态资源」的组合，静态站要显式声明 `assets.directory`，多一层配置就多一个出错点。
- 免费额度按**请求数**算（10 万/天），静态站用 **Pages** 是无限请求、免费带宽。
- Pages 的「Upload assets」**零配置**，拖文件夹就能上线，是这类单页站最省事的路径。

所以：能用 Pages 就用 Pages；已经连了 Workers 又不想重来，就用这份配置。
