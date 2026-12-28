# Selina 官网（GitHub Pages）

静态站点，无需构建：`site/` 目录就是 GitHub Pages 的发布根目录。
仓库 `younggpt0427/selina` 的 `main` 分支根目录放的就是本目录内容，
线上地址 **https://younggpt0427.github.io/selina/**。

## 目录

```
site/
  index.html            单文件首页：样式、脚本、图标、feed 全部内嵌（首屏 / 功能 / 确认 / 界面 / 更新日志 / 下载；ColorOS 官网式排版，Selina 2.1 色彩）
  404.html              404 页（同样自包含，回到首页指向 https://younggpt0427.github.io/selina/）
  .nojekyll             让 GitHub Pages 原样发布、不走 Jekyll
  _headers              Cloudflare Pages 响应头（GitHub Pages 会忽略，保留兼容）
  updates/feed.json     更新清单，App 的更新检查用同一份格式
  releases/             只放说明；DMG 不放这里（放 GitHub Releases）
```

`index.html` 自己就是源文件（由 `outputs/build_site_v4.py` 生成，改模板后重跑）：

- `<style>` 里的 `--icon` 是应用图标的 base64，`.app-icon` 用它画图标；
- `<script type="application/json" id="feed-data">` 内嵌一份 feed，断网或直接双击打开时页面也能显示版本号、下载信息和更新日志；放到网上后会再 `fetch('updates/feed.json')`，内容有变化就以远端为准；

本地预览：

```bash
python3 -m http.server -d site 8000
# 打开 http://localhost:8000
```

## 部署方式

### 方式 A：网页上传（GitHub 网页，不用装任何东西）

1. 打开 <https://github.com/younggpt0427/selina>。
2. **Add file → Upload files**，把 `site/` 里的内容拖进去（包括 `.nojekyll`）。
3. Commit 到 `main`，约一分钟后 GitHub Pages 自动更新。

### 方式 B：命令行（本地仓库）

```bash
# 首次
git clone https://github.com/younggpt0427/selina.git
cp -R site/. selina/
cd selina && git add -A && git commit -m "update site" && git push
```

### 首次开启 GitHub Pages（只需一次）

仓库 **Settings → Pages** → **Build and deployment**：

- Source 选 **Deploy from a branch**
- Branch 选 `main`，目录选 `/ (root)`，Save。

之后访问 **https://younggpt0427.github.io/selina/**。

## 安装包放哪：GitHub Releases

DMG 约 556 MB，不放 Pages 仓库，放仓库的 **Releases**。
`site/updates/feed.json` 里的 `download_url` 指向 Releases 资产链接：

```
https://github.com/younggpt0427/selina/releases/download/v2.1.5/Selina-2.1.5.dmg
```

上传步骤：仓库 → **Releases** → **Draft a new release** → Tag 填 `v2.1.5`、
标题填 `Selina 2.1.5` → 把 `Selina-2.1.5.dmg` 拖到附件区 → Publish release。

## 以后每次发版

1. 改版本号与日志：
   - `macos/Sources/Selina/DesignSystem.swift` 的 `SelinaAppInfo.version` / `build`
   - `macos/Sources/Selina/ChangelogView.swift` 的 `allEntries` 最前面插入新版本条目
2. 打包：`./制作安装包.command` → 产出 `macos/dist/Selina-<版本>.dmg` 与 `SHA256SUMS.txt`。
3. 把新 DMG 传到 GitHub Releases（见上）。
4. 写 feed（`summary` / `sections` / `published_at` 自动读 `ChangelogView.swift`；
   `size_bytes` / `sha256` 自动读 DMG 与 `SHA256SUMS.txt`）：
   ```bash
   python3 scripts/publish_update.py \
     --dmg macos/dist/Selina-<版本>.dmg \
     --download-url https://github.com/younggpt0427/selina/releases/download/v<版本>/Selina-<版本>.dmg
   ```
   可选：`--highlight "新增 …"`（可重复，最多 8 条；不传则取每组第一条，最多 4 条）、
   `--channel beta`、`--published-at 2026-12-28T10:00:00Z`、`--keep 5`（默认保留最近 3 个版本）、
   `--dry-run`（只打印不改文件）。
5. 重新生成站点：`python3 build_site_v4.py`（会同步写 `site/index.html` 与 `site/404.html`）。
6. 把 `site/` 改动上传到 GitHub（方式 A 或 B）。
7. 打开 https://younggpt0427.github.io/selina/ 看首屏版本号、下载按钮与更新日志是否变成新版本。
   `curl -s https://younggpt0427.github.io/selina/updates/feed.json | head` 也能直接看 feed。

页面上的版本号、日期、大小、build、SHA-256、下载按钮由 `index.html` 内嵌脚本从 feed
填入（内嵌 feed 与 `updates/feed.json` 由 `publish_update.py` 一起更新）。

## 让 App 从官网检查更新

`app/update_manager.py` 已内嵌默认更新源：

```python
DEFAULT_FEED_URL = "https://younggpt0427.github.io/selina/updates/feed.json"
```

- 不需要配置环境变量，App 默认就向官网清单检查更新；
- 需要临时换源（比如本地调试）时设置 `SELINA_UPDATE_FEED_URL` 覆盖；
- 云端清单连不上时，回退读本地 `STATE_DIR/updates/feed.json`（存在才读）；本地也没有时提示无法连接更新服务。

`download_url` 只接受 `https://`（或 localhost），`size_bytes` 与 `sha256` 会用来校验下载的 DMG。

## 注意

- 更新日志由 feed 的 `sections` 渲染，条目正文不要带 `新增 / 优化 / 修复` 前缀之外
  额外格式；页面会原样显示文字（用 `textContent` 写入，不解析 HTML）。
- GitHub Pages 的缓存约 10 分钟，更新 feed 后 App 端可能稍晚看到新版本。
