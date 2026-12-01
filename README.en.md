# HTML Upload

[简体中文](README.md) · **English**

HTML Upload is a command-line client and agent skill for Docs Service. It uploads a single local HTML file and returns a viewing link. It can also replace published content, update titles and tags, add favorites, and share with selected recipients. The CLI entry point is `bin/docsctl.py`. See [SKILL.md](SKILL.md) for the agent workflow.

## Quick start

Install Python 3.12 or later. The client uses only the standard library. Native Windows support covers Windows x64, PowerShell, and a local fixed NTFS volume. Generate a personal API key on the Docs Service API Key page and follow the [POSIX credential guide](references/credentials-posix.md) or [Windows credential guide](references/credentials-windows.md).

```bash
git clone https://github.com/yuanzh0u/html-upload.git
cd html-upload
python3.12 bin/docsctl.py me
python3.12 bin/docsctl.py upload ./report.html --summary "Summarizes this week's deliveries, open tasks, and next steps." --tag "Weekly report"
```

Use an existing UTF-8 HTML file in place of `./report.html` and write a summary that reflects its contents. In Windows PowerShell, use `python.exe` pointing to Python 3.12 or later in place of `python3.12`. The client connects to the Docs Service instance configured by this project and uses Docs API v2.

## Common operations

| Goal | Subcommand |
| --- | --- |
| Upload a new file and get a viewing link | `upload` |
| Replace the contents and keep the existing link | `replace` |
| Browse documents, view document details, or list tags | `list`, `get`, `tags` |
| Edit the title, summary, or tags | `edit` |
| Add or remove a favorite | `favorite`, `unfavorite` |
| Reconcile an upload or replacement with an unknown result | `resume` |
| Preview and confirm permanent deletion | `delete` |

See the [command reference](references/commands.md) for arguments, JSON output, and exit codes.

## Who can open a viewing link?

Readers must sign in and have access to the document. A new upload is visible only to the uploader by default. Use `--share-friend` or `--share-group` to specify recipients and review the outcome for each recipient in the command output.

## How do I recover an interrupted upload?

If the result of a write is unknown, follow the command output to run `resume`. The client reconciles the remote state and retries with the original request when recovery conditions allow. It never automatically resends an unknown request after 24 hours. See [local records and recovery rules](references/manifest.md).

## Related projects and tests

Use [HTML Studio](https://github.com/yuanzh0u/html-studio) to produce a single-file HTML document, then publish it to [Docs Service](https://github.com/yuanzh0u/docs-service) with HTML Upload.

```bash
python3.12 -m unittest discover -s tests -v
```

The tests use fake credentials and temporary directories. See the [Windows validation report](docs/windows-validation.md) for results from a native Windows machine.
