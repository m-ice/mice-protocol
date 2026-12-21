# M-ICE 应用协议中心

[在线入口](https://m-ice.github.io/mice-protocol/) · [联系开发者](mailto:unaos@qq.com)

GitHub Pages 从 `main` 分支的 `/docs` 目录发布。所有页面都是静态文件，无需构建。站内链接使用相对路径，支持在 GitHub 项目路径下直接打开。

| 应用 | 版本 | 用户协议 | 隐私政策 |
| --- | --- | --- | --- |
| 口袋汪 | iOS | [用户协议](https://m-ice.github.io/mice-protocol/pocketpup/terms.html) | [隐私政策](https://m-ice.github.io/mice-protocol/pocketpup/privacy.html) |

## 添加项目

1. 在 `docs/` 下以项目英文短名创建独立目录，放入 `logo.png`、`terms.html` 和 `privacy.html`。发布后保持文件路径稳定，让应用商店和旧版本的链接继续有效。
2. 在 `docs/index.html` 的 `.projects` 中复制一个 `article`，修改项目名称、平台、简介、日期、图片与链接。为标题使用独立的 ID，同时更新 `aria-labelledby`。
3. 确认两份文档的适用平台、开发者信息、权限、联系方式和更新日期与对应应用一致。文档之间使用同目录的相对链接，通过 `../index.html` 返回总入口。
4. 本地运行 `python3 -m http.server 8000 --bind 127.0.0.1 --directory docs`，访问 [本地入口](http://127.0.0.1:8000/) 验证，更新上表并提交。发布后检查线上链接。
