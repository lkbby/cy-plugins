# cy-plugins

cy 插件的公开分发仓库。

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


