# cy-plugins

cy 插件的公开分发仓库（仅存放构建产物与仓库清单，源码在私有仓库）。

## 安装方法

在卫月框架（Dalamud）设置 → 自定义插件仓库 → 添加：

```
https://cdn.jsdelivr.net/gh/lkbby/cy-plugins@latest/repo.json
```

添加后在插件安装器中搜索 `cy` 即可一键安装 / 更新。`@latest` 会自动指向最新发布的 tag。

> 若 `@latest` 因 CDN 缓存尚未刷新到最新版，可临时改用固定版本地址（每次发版都会打同名 tag）：
> `https://cdn.jsdelivr.net/gh/lkbby/cy-plugins@v0.2.39/repo.json`
>
> 若 jsDelivr 整体不通，也可用 GitHub 源（国内建议开 Watt Toolkit 加速）：
> `https://raw.githubusercontent.com/lkbby/cy-plugins/main/repo.json`

## 发版说明（维护者）

每次发布新版本需：
1. 源码仓库 `cy`：bump 版本（csproj + cy.json）、更新 `cy_up.md`、构建 Release。
2. 本仓库：用新产物重打 `cy.zip`，更新 `repo.json` 的版本号，并把其中 4 个链接（`IconUrl` + 3 个 `DownloadLink*`）里的 tag 改成新版本号（如 `@v0.2.40`）。
3. 提交后打同名 tag 并推送：`git tag v0.2.40 && git push origin v0.2.40`。
4. 刷新 jsDelivr 缓存（GET 请求即可）：
   - `https://purge.jsdelivr.net/gh/lkbby/cy-plugins@latest/repo.json`
   - `https://purge.jsdelivr.net/gh/lkbby/cy-plugins@latest/cy.zip`
   - `https://purge.jsdelivr.net/gh/lkbby/cy-plugins@latest/icon.png`

## 仓库内容

- `repo.json` — Dalamud 自定义仓库清单
- `cy.zip` — 插件分发包（含 cy.dll、cy.json、cy.deps.json、bg.png、bg2.png、images/icon.png）
- `icon.png` — 插件图标（供安装器列表显示）
