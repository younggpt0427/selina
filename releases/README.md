# releases/

DMG 安装包**不要**放进这个目录。

Cloudflare Pages 单文件上限 25 MiB，而 `Selina-2.1.4.dmg` 约 556 MB，上传会被拒绝。
安装包放在 Cloudflare R2（公开桶，得到 `https://pub-xxxx.r2.dev/Selina-2.1.4.dmg` 这样的地址），
或 GitHub Releases。地址写进 `updates/feed.json` 的 `download_url`：

```bash
python3 scripts/publish_update.py \
  --version 2.1.4 \
  --dmg macos/dist/Selina-2.1.4.dmg \
  --download-url https://pub-xxxx.r2.dev/Selina-2.1.4.dmg
```

详见 `site/README.md`。
