# Port4 — 家具产品设计作品集

一个静态单页作品集网站：Hero、作品系列、工艺、流程、关于与联系。

## 预览

直接用浏览器打开 `index.html`，或启动本地服务：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

`index.html` 即资料库中的「单文件完整版」：样式、脚本和图片全部内嵌，双击即可打开，无需本地服务。资料库「② 可编辑源文件」完整镜像在 `source/` 目录，每一次资料库更新都会全量覆盖同步。

## 部署到 Cloudflare Pages（推荐，长期地址）

线上地址：**https://lport4.pages.dev**

```bash
npm i -g wrangler     # 首次
wrangler login        # 首次，浏览器授权
node build.js         # 把站点文件收进 dist/
wrangler pages deploy # 读取 wrangler.toml 的 pages_build_output_dir
```

若使用 Cloudflare Pages 的 Git 自动部署，请在项目设置里把 Build command 设为
`npm run build`（或 `node build.js`），Build output directory 设为 `dist`。
仓库中也提交了生成好的 `dist/`，因此即使未配置构建命令也能直接发布。

Pages 项目名固定为 `lport4`，每次部署都会保留历史版本、可在控制台回滚，
不会像 Workers 那样整个脚本被清掉就没了。`<hash>.lport4.pages.dev` 是每次部署的独立预览地址。

## 部署到 Cloudflare Workers（备选）

地址：`https://port4.angelymha.workers.dev` — 曾出现部署后被从账号里删除的情况，不作为主地址。

```bash
node build.js && npx wrangler deploy
```

## 部署到 GitHub Pages

仓库 Settings → Pages → Source 选择 `main` 分支根目录（`/`），保存后访问：

```
https://guleekangel.github.io/lport4/
```

## 结构

```
index.html          单文件完整版（部署用；样式/脚本/图片内嵌）
app.js              站点脚本（源文件副本）
styles.css          站点样式（源文件副本）
assets/images/      站点图片（源文件副本，10 张）
source/             资料库「② 可编辑源文件」完整镜像
  index.html          可编辑页面结构
  app.js / styles.css 可编辑脚本与样式
  assets/images/      10 张 WebP 原图
build.js            生成 dist/（只拷站点需要的文件）
wrangler.toml       Cloudflare Pages 项目配置
```

单文件完整版不加载外部字体，断网时回退到系统字体，显示不受影响。
