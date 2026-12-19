# Screen HUD 公共索引

在 Screen HUD 的插件库选择 GitHub，连接 alvinfunborn/screen-hud-registry。桌面端固定官方公钥，并独立验证下载包的签名和清单。

## 审核

发布者提交版本、源码、访问范围、公钥和 Release 摘要。维护者应核对发布来源和权限，检查版本递增及兼容性。变更必须递增 sequence，撤回的摘要加入 revoked 并从有效条目移除。维护者在可信设备签署 index.json，签名文件为 index.json.sig。请保留 LF 换行。

使用 python verify.py --download 复核公开资产。PR 检查使用基准分支的只读校验器，验证新资产签名、摘要和清单。下载内容不执行。签名只能标识对应公钥，代码安全仍需人工审核。
