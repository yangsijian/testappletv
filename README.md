# Apple TV 套餐落地页

这是一个纯静态网站，可直接部署到 GitHub Pages、Netlify、Vercel 或 Cloudflare Pages。

## 文件结构

- `index.html`
- `styles.css`
- `netlify.toml`
- `vercel.json`

## 本地预览

```bash
cd /Users/macmini/Documents/Playground
python3 -m http.server 8080
```

打开：

```text
http://127.0.0.1:8080
```

## 部署到 GitHub Pages

1. 在 GitHub 新建一个仓库。
2. 把当前目录文件推上去。
3. 进入仓库 `Settings` -> `Pages`。
4. `Build and deployment` 里选择：
   - `Source`: `Deploy from a branch`
   - `Branch`: `main`，目录选 `/ (root)`
5. 保存后等待 GitHub Pages 生成站点。

如果你的仓库名不是用户主页仓库，访问地址通常会是：

```text
https://<你的用户名>.github.io/<仓库名>/
```

## 部署到 Netlify

### 方法 1：直接拖拽

1. 打开 Netlify 后台。
2. 选择 `Add new site`。
3. 把整个 `/Users/macmini/Documents/Playground` 目录拖进去。

### 方法 2：连接 GitHub

1. 把项目推到 GitHub。
2. 在 Netlify 里选择 `Import from Git`。
3. 选择这个仓库。
4. 构建设置留空：
   - `Build command`: 不填
   - `Publish directory`: `.`

## 部署到 Vercel

1. 把项目推到 GitHub。
2. 在 Vercel 导入这个仓库。
3. Framework Preset 选 `Other`。
4. 保持默认，不需要构建命令。

## 可直接上传的目录

当前目录本身就是部署根目录：

`/Users/macmini/Documents/Playground`

## 说明

- 这是纯静态页，不需要 Node.js 构建。
- 只要平台支持静态文件托管，就可以直接上线。
- 如果后续你要绑定自定义域名，可以在托管平台里单独配置。
