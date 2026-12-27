# BMW CIC 主机插件发布仓库

集中发布 BMW CIC（C08–C1A）主机相关插件的成品安装包、SHA256 校验清单与说明文档。

## 目录结构

按插件分一级目录，每个插件下再按版本号分目录，每个版本目录内含安装包 ZIP、`*SHA256SUMS*.txt` 校验清单、许可与说明：

```
<插件名>/<版本号>/
├── BMW-CIC-<插件>-Install-<版本号>.zip
├── INSTALL_SHA256SUMS.txt
├── LICENSE.txt
└── README.md
```

当前插件目录：

| 插件目录 | 说明 |
| --- | --- |
| [bmw-cic-SportData/](./bmw-cic-SportData/) | 运动模式水温/油温等车况数据插件 |
| [bmw-cic-CarPlay/](./bmw-cic-CarPlay/) | Apple CarPlay 插件（CPPlugin） |

> 旧布局（版本号直接位于仓库根目录）已迁移至对应插件目录；标签 `v1.0.4cn` 与已发布的 GitHub Release 下载直链保持不变。

## WorkBuddy 分享下载页源目录

`publish/<版本名>/` 存放通过 WorkBuddy「发布为应用」生成的对外分享下载页（含 `index.html` 与安装包），按统一约定放在对应 GitHub 项目下并纳入 Git，不放 WorkBuddyFile 草稿区；该目录不参与 GitHub Release 工作流。

| 分享页面 | 本地源目录 | 线上链接 |
| --- | --- | --- |
| CIC运动模式安装包 | [publish/v1.0.4cn/](./publish/v1.0.4cn/) | https://cic-sport-data-cn.app.workbuddy.host/?sharecode=NJO3B4C6EE |

> 另一个分享页「CIC CarPlay 安装包」的源目录在统一仓库 `CharlesZhou-unified/bmw-cic-CP_SD/publish/2026.12.24-E90-CN/`，遵循同一规则。

## 发布索引

| 插件 / 版本 | 说明 | 目录 | Release |
| --- | --- | --- | --- |
| Sport Data v1.0.4cn | 水温、油温等车况数据插件；基于官方 v1.0.4，菜单采用原厂 SID 3864「运动模式」，内置 B1203-490-1143A-Build72 HMI Profile | [bmw-cic-SportData/v1.0.4cn/](./bmw-cic-SportData/v1.0.4cn/) | `v1.0.4cn` |
| CarPlay 2026.12.16_CN | 基于官方稳定版 2026.12.16 的中文版，无广告，仅替换两个 `.so` 的语言表，其余逐字节一致 | [bmw-cic-CarPlay/2026.12.16_CN/](./bmw-cic-CarPlay/2026.12.16_CN/) | `bmw-cic-CarPlay-2026.12.16_CN` |

下载直链（Release 发布后生效）：
- `https://github.com/Charleszxm/bmw-cic-plugin/releases/download/v1.0.4cn/BMW-CIC-SportData-Install-v1.0.4cn.zip`
- `https://github.com/Charleszxm/bmw-cic-plugin/releases/download/bmw-cic-CarPlay-2026.12.16_CN/cic_install-2026.12.16_CN.zip`

## 发布流程（自动化）

1. 在仓库根建插件目录（如 `bmw-cic-CarPlay/`），需要发布时在其下新建版本目录（如 `v1.0.0/`）。
2. 将安装包 ZIP 与 `*SHA256SUMS*.txt` 放进该版本目录，提交到 `main`。
3. 打标签并推送：

```
# 版本号标签：工作流会在所有 <插件名>/<版本号> 中查找
git tag v1.0.5cn
git push origin main --tags

# 若不同插件版本号可能重复，用带插件名的标签精确定位 <插件名>/<版本号>
git tag bmw-cic-CarPlay-v1.0.0
git tag bmw-cic-CarPlay-2026.12.16_CN
git push origin main --tags
```

`.github/workflows/release.yml` 会自动校验 ZIP 的 SHA256 是否在清单中，并用 GitHub 内置的 `GITHUB_TOKEN` 创建/更新同名 Release 与附件，无需个人访问令牌。也可在 Actions 页面手动触发 `Publish CIC plugin release` 并指定标签。

## 许可与声明

所有发布内容按 [MITNC-NC-1.0](./LICENSE.txt) 许可提供：允许完全免费的个人与非商业社区分享；禁止收费分发、收费安装、打包售卖或任何商业用途，转发须保留包内 `LICENSE`。软件按「现状」提供，不附带任何担保，改装与用车风险由使用者自行承担。
