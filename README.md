# cleanup-claude

Claude 账号被封后，这台电脑上仍会留下旧账号的登录凭据、客户端缓存和浏览器站点数据。cleanup-claude 帮你在 Windows 或 macOS 上先只读盘点这些残留，核对清单后逐项清理，再让新账号登录——减少新旧账号被本机数据关联的风控点。清理仅影响本机，无法解除平台封禁，也不保证账号不再被封。

[下载项目 ZIP](https://github.com/cljhadream/cleanup-claude/archive/refs/heads/main.zip) · [完整使用说明](使用说明.md)

## 第一次使用

解压项目，在包含 scripts 文件夹的目录打开终端。安装 Python 3.10 或更新版本后，先运行只读检查。

| 系统 | 检查客户端 | 盘点浏览器配置 |
| --- | --- | --- |
| Windows | `py -3 scripts/local_cleanup.py audit` | `py -3 scripts/browser_inventory.py` |
| macOS | `python3 scripts/local_cleanup.py audit` | `python3 scripts/browser_inventory.py` |

也可以让具备本机权限的独立 AI 工具打开 [SKILL.md](SKILL.md)，告诉它：“先列出旧账号相关数据的位置、清理影响和恢复位置，等我确认后再执行。”请先退出待清理的客户端。

## 如何决定清理范围

- **客户端**：核对 Claude Code 和 Desktop 的登录状态、缓存和网站存储。默认保留项目和 CLI 会话；macOS 上若选择整块 Desktop 持久数据，请先检查其中的 Cowork 会话与附件。
- **浏览器**：逐个核对用户配置，只处理选定的 Claude 网站数据。浏览器操作需要相应的界面权限。
- **恢复副本**：确认清单后，工具先备份并校验。Windows 使用隔离恢复目录，macOS 使用独立的废纸篓批次。保留副本，直到确认所需资料完整。

## 使用教程与环境自查

由 Gutast AI 整理项目介绍与中文入门入口：

- [Claude 封号后本地清理指南：Windows / Mac 使用教程](https://www.gutast.com/claude-cleanup?utm_source=github&utm_medium=referral&utm_campaign=cleanup_claude)
- [免费 Claude IP 检测](https://www.gutast.com/claude-ip?utm_source=github&utm_medium=referral&utm_campaign=cleanup_claude)：查看浏览器出口与连接环境；检测分数仅供参考。
- [Claude 账号安全常见问题](https://www.gutast.com/blog/claude-account-safety-faq)

### Claude KYC 身份认证咨询

遇到身份认证提示？[联系 Gutast KYC 客服](https://www.gutast.com/claude-cleanup?utm_source=github&utm_medium=referral&utm_campaign=cleanup_claude&utm_content=kyc_cta#kyc)，了解办理流程。认证失败，全额退还本次 KYC 服务费。证件请在平台官方认证页面提交。

工具免费使用；咨询与订阅服务独立于清理功能。清理不能解除封号，也不保证账号安全。
