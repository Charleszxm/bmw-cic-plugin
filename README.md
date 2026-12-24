# BMW CIC 主机插件发布仓库

集中发布 BMW CIC（C08–C1A）主机相关插件的成品安装包、SHA256 校验清单与说明文档。每个插件或版本独占一个子目录，并在 GitHub Releases 中发布对应附件与下载直链。

## 发布索引

| 插件 / 版本 | 说明 | 目录 | Release |
| --- | --- | --- | --- |
| Sport Data v1.0.4cn | 水温、油温等车况数据插件；基于官方 v1.0.4，菜单采用原厂 SID 3864「运动模式」，内置 B1203-490-1143A-Build72 HMI Profile | [v1.0.4cn/](./v1.0.4cn/) | `v1.0.4cn` |

下载直链（Release 发布后生效）：
`https://github.com/Charleszxm/bmw-cic-plugin/releases/download/v1.0.4cn/BMW-CIC-SportData-Install-v1.0.4cn.zip`

## 发布流程（自动化）

新增版本时，把安装包 ZIP 与 `*SHA256SUMS*.txt` 放进以标签命名的目录（如 `v1.0.5cn/`），提交后打标签并推送：

```
git tag v1.0.5cn
git push origin main --tags
```

`.github/workflows/release.yml` 会自动校验 ZIP 的 SHA256 是否在清单中，并用 GitHub 内置的 `GITHUB_TOKEN` 创建/更新同名 Release 与附件，无需个人访问令牌。也可在 Actions 页面手动触发 `Publish CIC plugin release` 并指定标签。

## 许可与声明

所有发布内容按 [MITNC-NC-1.0](./LICENSE.txt) 许可提供：允许完全免费的个人与非商业社区分享；禁止收费分发、收费安装、打包售卖或任何商业用途，转发须保留包内 `LICENSE`。软件按「现状」提供，不附带任何担保，改装与用车风险由使用者自行承担。
