# 格消 · GitHub Pages 支持站

这个目录是 App Store 要填的两个公开页面，纯静态，不需要构建。

## 1. 文件

| 文件 | 用途 |
| --- | --- |
| `index.html` | 站点首页，可作 Marketing URL |
| `support.html` | 支持页，填 App Store 的「支持 URL」 |
| `privacy.html` | 隐私政策，填 App Store 的「隐私政策 URL」 |

## 2. 推荐做法：用户站根域名

目标 URL：

- `https://cachio666.github.io/`
- `https://cachio666.github.io/support.html`
- `https://cachio666.github.io/privacy.html`

步骤：

1. 登录 GitHub，确认用户名是 `Cachio666`。
2. 新建 **public** 仓库，名字必须是 `Cachio666.github.io`（这是 GitHub Pages 的用户站规则）。
3. 把本目录的 `index.html`、`support.html`、`privacy.html` 放到仓库**根目录**（不要多套一层 `site/`）。
4. 仓库 → Settings → Pages → Build and deployment：
   - Source：`Deploy from a branch`
   - Branch：`main`，文件夹 `/ (root)`
   - Save
5. 等 1–3 分钟，打开 Actions 或 Pages 页面看部署状态。
6. 用无痕窗口访问三个 URL，确认都是 200、没有登录墙。
7. 回到 App Store Connect，把支持 / 隐私 URL 填成上面两个地址（`index.html` 可作 Marketing URL）。

## 3. 备选：项目仓库

如果不想用用户站，也可以建 `gexiao-site` 这类项目仓库，URL 会变成：

- `https://cachio666.github.io/gexiao-site/`
- `https://cachio666.github.io/gexiao-site/support.html`
- `https://cachio666.github.io/gexiao-site/privacy.html`

那就把 `metadata-zh-Hans.md`、`metadata-en-US.md`、`privacy-policy.md` 里的 URL 同步改掉。**不要两种混用**，否则 App Store 里会出现 404。

## 4. 上线检查

- [ ] `index.html`、`support.html`、`privacy.html` 都在根目录
- [ ] 三个 URL 无痕窗口可打开
- [ ] 支持页邮箱是 `yren4416@gmail.com`
- [ ] 隐私页写的还是「1.0 不收集数据」
- [ ] Settings → Pages 里 HTTPS 已开启（Enforce HTTPS）
- [ ] App Store Connect 的支持 / 隐私 URL 与实际上线地址完全一致
- [ ] 没有把 App 源码、`project.yml`、证书放进这个公开仓库

## 5. 以后改

- 1.1 加广告 / 内购时，先改 `privacy.html` 的广告章节和 `support.html` 的 FAQ，再发版。
- 换自定义域名时，先在这个仓库配 CNAME、DNS 和 HTTPS，再改 App Store Connect；不要先改 App Store 再换域名。
