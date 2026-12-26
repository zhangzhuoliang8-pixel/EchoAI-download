# Echo AI for watch · 静态 APK 下载站

这是一个零构建、零后端依赖的纯静态下载页，面向 Wear OS 手表浏览器。页面只使用同源静态文件（`index.html`、`app-icon.png`、`EchoAI-latest.apk`），主下载按钮是原生 HTML 链接 `./EchoAI-latest.apk`，不依赖 JavaScript，也不请求任何外部脚本、CSS、字体、图片或接口。界面仅使用黑、白、灰三色，唯一保留彩色的是应用图标 `app-icon.png`。

`download-site/` 目录本身就是一个完整的独立仓库根目录：可以直接作为一个新的 GitHub 仓库上传，然后接入 Cloudflare Pages 部署。

## 目录结构

| 文件 | 说明 |
| --- | --- |
| `index.html` | 唯一页面文件，CSS 与渐进增强脚本全部内联；界面采用纯黑、白、灰单色主题 |
| `app-icon.png` | 应用图标（512×512 PNG，黑底双蓝圆），页面顶部图标与 favicon 共用同源文件 |
| `EchoAI-latest.apk` | 当前正式签名 APK，主按钮直接下载该文件 |
| `_headers` | Cloudflare Pages 响应头配置，仅作用于 `/EchoAI-latest.apk` |
| `README.md` | 本说明文档 |

## 当前版本信息

| 项目 | 内容 |
| --- | --- |
| 应用名 | Echo AI for watch |
| 版本 | V0.3（versionCode 3） |
| 包名 | watch.zl.echo.compose |
| APK 文件 | `EchoAI-latest.apk` |
| 文件大小 | 2,656,782 字节（约 2.53 MiB） |
| SHA-256 | `71A54FB8F823D9CCFB2BB0F5A75525E20201D6619CE5A48101A9AD264D70BDAE` |

## 一、作为独立 GitHub 仓库上传

上传后，仓库根目录应当直接是下面这样（不要多套一层 `download-site/` 目录）：

```text
<仓库名>/
├── index.html
├── app-icon.png
├── EchoAI-latest.apk
├── _headers
└── README.md
```

### 方式 A：GitHub 网页上传

1. 登录 GitHub，点击右上角 `+` → `New repository`。
2. 填写仓库名（例如 `echoai-download`），选择 `Public`；不要勾选 `Add a README file`、`.gitignore` 或 `license`，创建一个空仓库。
3. 在仓库页面点击 `uploading an existing file`，把 `download-site/` 中的五个文件（`index.html`、`app-icon.png`、`EchoAI-latest.apk`、`_headers`、`README.md`）一起拖入上传区域。
4. 填写提交说明，例如 `Add Echo AI for watch static download site`，点击 `Commit changes`。
5. 确认仓库根目录能看到 `index.html` 和 `EchoAI-latest.apk`，而不是 `download-site/index.html`。

> 注意：新仓库中不要保留会忽略 `*.apk` 的 `.gitignore` 规则，否则 `EchoAI-latest.apk` 无法提交。

### 方式 B：命令行推送

在 `download-site/` 目录下执行（把 `<你的用户名>` 和 `<仓库名>` 换成实际值）：

```powershell
git init
git add index.html app-icon.png EchoAI-latest.apk _headers README.md
git commit -m "Add Echo AI for watch static download site"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

请确认当前目录是新建的独立仓库（`git rev-parse --show-toplevel` 应指向 `download-site` 目录），不要误推到其他已有仓库。

## 二、部署到 Cloudflare Pages

1. 登录 Cloudflare Dashboard。
2. 进入 `Workers & Pages` → `Create` → `Pages` → `Connect to Git`。
3. 按提示授权 GitHub，选择上一步创建的仓库（例如 `echoai-download`）。
4. 填写构建配置：
   - **Project name**：自定义项目名（决定默认访问域名 `https://<项目名>.pages.dev`）
   - **Production branch**：`main`
   - **Framework preset**：`None`
   - **Build command**：留空
   - **Build output directory**：`/`
5. 点击 `Save and Deploy`，等待部署状态变为成功。
6. 部署完成后，访问 Cloudflare 提供的 `https://<项目名>.pages.dev` 即可。在 Wear OS 手表浏览器中打开该地址，点击页面上的“下载 APK”按钮即可下载 `EchoAI-latest.apk`。

部署后，`_headers` 会对 `https://<项目名>.pages.dev/EchoAI-latest.apk` 生效：

- `Content-Type: application/vnd.android.package-archive`
- `Content-Disposition: attachment; filename="EchoAI-0.3-release.apk"`
- `Cache-Control: public, max-age=3600`
- `X-Content-Type-Options: nosniff`

可选：在 Cloudflare Pages 项目的 `Custom domains` 中绑定自己的域名。

## 三、下次发版的更新步骤

1. 用新的正式签名 APK 替换本目录的 `EchoAI-latest.apk`（保持文件名不变；不要重新签名、解包或修改 APK）。
2. 更新 `index.html` 中的版本号、`versionCode`、文件大小（MB 与字节数）和更新日志；必要时同步 `<title>`、`meta description` 与页脚信息。如应用图标有变，同时替换 `app-icon.png`（保持 512×512 PNG，文件名不变）。
3. 更新 `_headers` 中 `Content-Disposition` 的文件名，例如新版本改为 `filename="EchoAI-0.3-release.apk"`。
4. 更新本 README 中的“当前版本信息”（版本、大小、SHA-256）。
5. 在本地核对新 APK 的大小和 SHA-256：

   ```powershell
   (Get-Item -LiteralPath .\EchoAI-latest.apk).Length
   (Get-FileHash -LiteralPath .\EchoAI-latest.apk -Algorithm SHA256).Hash
   ```

6. 提交并推送到 GitHub：

   ```powershell
   git add index.html app-icon.png _headers README.md EchoAI-latest.apk
   git commit -m "Release Echo AI for watch V0.3"
   git push
   ```

7. Cloudflare Pages 会自动检测 `main` 分支的新提交并重新部署，无需手动构建。

> 由于 APK 配置了 `Cache-Control: public, max-age=3600`，替换文件后浏览器或 CDN 最长可能缓存旧文件 1 小时；如需立即生效，可在 Cloudflare 控制台清理缓存或等待缓存过期。发版后建议实际打开 `https://<项目名>.pages.dev/` 点击下载，核对下载文件的大小与 SHA-256。

## 四、文件大小与 Git LFS

当前 APK 大小为 2,719,302 字节（约 2.7 MB，约 2.59 MiB），远低于：

- Cloudflare Pages 单文件 25 MiB 的限制；
- GitHub 单文件 100 MB 的限制（GitHub 对超过 50 MB 的文件给出警告）；
- GitHub 网页端上传单文件约 25 MB 的限制。

因此当前**不需要 Git LFS**，直接随仓库提交即可。如果未来 APK 增长到超过 100 MB，再考虑 Git LFS 或外部对象存储。

## 五、版本信息维护方式（不自动读取 echoai1.xyz）

本页是纯静态页面，**不会**自动请求 `echoai1.xyz` 的版本接口，也不依赖任何后端接口才能显示或下载。页面上的版本号、文件大小、更新日志都写在 `index.html` 中，由发版时手动维护。

这样做可以避免跨域（CORS）问题、后端或接口故障导致页面空白或按钮失效，也不会在页面中暴露任何管理接口或密钥。

如果以后希望“发布新版本后页面自动显示最新版本”，需要额外增加服务端能力，例如：

- 在 Cloudflare Pages 项目中增加 Pages Function（`/functions/` 目录）作为同源代理，由它请求版本信息；或
- 提供服务端已配置好 CORS 的版本查询接口，以及一个始终指向最新 APK 的稳定下载地址。

在引入 Pages Function 之前，请继续按“下次发版的更新步骤”手动更新静态内容。

## 六、Wear OS 浏览器兼容与兜底

部分 Wear OS 自带浏览器或内嵌浏览器可能不支持直接下载 APK，或受系统“安装未知应用”权限限制。页面已提供兜底：

1. 页面底部的“下载链接”区域默认显示可长按选中的链接文本；启用 JavaScript 时会自动显示当前完整地址（`https://<项目名>.pages.dev/EchoAI-latest.apk`）并提供“复制链接”按钮。
2. 页面文案会引导用户复制链接后，在手机浏览器中打开并下载安装。
3. 安装时如系统提示，需要允许当前浏览器或文件管理器“安装未知应用”。

即使关闭 JavaScript，主按钮 `<a href="./EchoAI-latest.apk" download>下载 APK</a>` 仍然是原生同源链接，可以直接下载；只有“完整地址自动显示 / 一键复制”的增强功能不可用。Wear OS 上如果无法直接下载或安装，请复制页面上的链接到手机浏览器打开并下载。

## 七、可选：现有备用下载地址

当前线上已有一个指向同一正式签名 APK 的备用下载地址：

`https://echoai1.xyz/api/echo/download/apk/1798301111687-49fnc738k.apk`

该地址**没有**写进 `index.html`：默认主按钮始终使用同源 `./EchoAI-latest.apk`，页面不引用任何外部域名。只有同源 APK 无法下载的极端情况下，才需要人工使用此备用地址。

## 八、本地验证方式

本页面不需要任何构建步骤，也不需要 Node.js。可以用任意静态文件服务器预览：

```powershell
# 在 download-site 目录下启动本地静态服务器（Python 3）
python -m http.server 8787
```

然后浏览器打开 `http://localhost:8787/`：

1. 点击“下载 APK”，确认请求路径为 `/EchoAI-latest.apk`，下载文件大小与上方一致。
2. 在浏览器开发者工具中临时禁用 JavaScript 后刷新，确认“下载 APK”按钮仍可直接下载，页面无空白或报错。
3. 将视口宽度调到 192px–240px，确认无横向滚动条、主按钮完整可见、更新日志编号与文字不重叠。
4. 核对 APK 完整性：

   ```powershell
   (Get-Item -LiteralPath .\EchoAI-latest.apk).Length
   (Get-FileHash -LiteralPath .\EchoAI-latest.apk -Algorithm SHA256).Hash
   ```

   预期大小 `2656782` 字节，SHA-256 为 `71A54FB8F823D9CCFB2BB0F5A75525E20201D6619CE5A48101A9AD264D70BDAE`。

注意：`python -m http.server` 不会读取 `_headers`，响应头只在 Cloudflare Pages 部署后生效。

## 安全说明

本仓库只包含公开的静态下载页和正式签名 APK，不包含任何管理密钥、Token、密码、数据库地址或管理接口地址。后续维护时请不要把 `.env`、私钥、签名文件（`.jks` / `.keystore`）或部署凭据提交到仓库。APK 必须保持原正式签名，不要重新签名、压缩或解包。


