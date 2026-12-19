# Screen HUD 公共索引

用户可在 Screen HUD 插件库连接 GitHub 仓库 `alvinfunborn/screen-hud-registry`。也可以导入作者直接分享的 .hudplugin 文件，或使用其他公开索引。提交公共索引是可选步骤。

## 兼容性

Screen HUD 1.1 起支持 API 2。声明可选资源时，索引验证器检查 GitHub 固定提交、文件大小和摘要格式。宿主按用户操作下载并校验。修改验证规则和提交新插件分两次送审，检查始终使用主分支上的验证器。

## 提交版本

1. 在自己的仓库发布 Release，标签为 vX.Y.Z，附件名为 <id>-X.Y.Z.hudplugin。提供源码、变更说明和所需访问范围。
2. 在 index.json 的 entries 填写 id、title、version、api、runtime、repository 和 sha256。摘要取自包内 payload 的 UTF-8 字节。更新时保留 ID、仓库及运行方式，提高三段式版本号。
3. 修改索引时递增 sequence。撤回版本须从 entries 移除，并将摘要追加到 revoked。修改说明无需更改序号。
4. 运行 python verify.py --download 后提交 PR。检查任务只解析清单及变更资产，不执行插件代码。维护者仍需复核来源和权限。

摘要只检查内容一致性。公开收录和通过自动检查都无法保证插件安全。详见 [Screen HUD SDK](https://github.com/alvinfunborn/screen-hud/blob/main/docs/sdk.md)。
