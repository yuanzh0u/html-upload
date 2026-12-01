# HTML Upload

**简体中文** · [English](README.en.md)

HTML Upload 是 Docs Service 的命令行客户端和 Agent 技能，用于上传本地单个 HTML 文件并返回阅读链接。它也可以替换已发布文档的正文、更新标题和标签、收藏文档，或按指定对象分享。命令入口是 `bin/docsctl.py`，Agent 工作流见 [SKILL.md](SKILL.md)。

## 快速开始

需要 Python 3.12 或更高版本，仅使用标准库。原生 Windows 支持 Windows x64、PowerShell 和本机固定 NTFS 磁盘。使用前在 Docs Service 的 API Key 页面生成个人 Key，按 [POSIX 凭据说明](references/credentials-posix.md)或 [Windows 凭据说明](references/credentials-windows.md)配置。

```bash
git clone https://github.com/yuanzh0u/html-upload.git
cd html-upload
python3.12 bin/docsctl.py me
python3.12 bin/docsctl.py upload ./report.html --summary "汇总本周交付、待办事项和下一步安排。" --tag "周报"
```

在运行上传示例前，把 `./report.html` 换成已有的 UTF-8 HTML 文件，并用实际内容填写摘要。Windows PowerShell 中将 `python3.12` 换成指向 Python 3.12 或更高版本的 `python.exe`。当前客户端连接项目配置的 Docs Service 实例，使用 Docs API v2。

## 常见操作

| 目标 | 子命令 |
| --- | --- |
| 上传新文件并取得阅读链接 | `upload` |
| 沿用原链接替换正文 | `replace` |
| 查询清单、文档详情或已有标签 | `list`、`get`、`tags` |
| 修改标题、摘要或标签 | `edit` |
| 收藏或取消收藏 | `favorite`、`unfavorite` |
| 核对并恢复结果未知的上传或替换 | `resume` |
| 预览并确认永久删除 | `delete` |

参数、JSON 输出和退出码见[命令参考](references/commands.md)。

## 谁可以打开链接？

阅读者需要登录并拥有文档访问权限。新上传的文档默认仅上传者可读。可以用 `--share-friend` 或 `--share-group` 指定分享对象，并在命令输出中逐项核对结果。

## 上传中断后怎么恢复？

如果写入结果未知，按命令输出使用 `resume`。客户端会核对远端状态，在满足恢复条件时使用原请求继续。超过 24 小时的未知请求不会自动重发。具体条件见[本地记录与恢复规则](references/manifest.md)。

## 相关项目与验证

用 [HTML Studio](https://github.com/yuanzh0u/html-studio)制作单文件 HTML，再用 HTML Upload 发布到 [Docs Service](https://github.com/yuanzh0u/docs-service)。

```bash
python3.12 -m unittest discover -s tests -v
```

测试使用假凭据和临时目录。原生 Windows 实机结果见 [Windows 验证记录](docs/windows-validation.md)。
