# cy-plugins

cy 插件的公开分发仓库（仅存放构建产物与仓库清单，源码在私有仓库）。

## 安装方法

在卫月框架（Dalamud）设置中添加自定义插件仓库：

```
https://raw.githubusercontent.com/lkbby/cy-plugins/main/repo.json
```

添加后在插件安装器中搜索 `cy` 即可一键安装 / 更新。

> 国内网络若 `raw.githubusercontent.com` 访问不稳定，可开启 Watt Toolkit 的 GitHub 加速，或把上述域名换为 jsDelivr 镜像：
> `https://cdn.jsdelivr.net/gh/lkbby/cy-plugins@main/repo.json`（下载链接同理把 `raw.githubusercontent.com/lkbby/cy-plugins/main` 替换为 `cdn.jsdelivr.net/gh/lkbby/cy-plugins@main`）。

## 仓库内容

- `repo.json` — Dalamud 自定义仓库清单
- `cy.zip` — 插件分发包（含 cy.dll、cy.json、bg.png、bg2.png、images/icon.png）
- `icon.png` — 插件图标（供安装器列表显示）
