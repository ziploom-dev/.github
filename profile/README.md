<p align="center">
  <a href="https://ziploom.dev/?utm_source=github"><img src="https://ziploom.dev/apple-touch-icon.png" width="72" alt="ZipLoom"></a>
</p>

<h3 align="center">Your AI Built The App. ZipLoom Makes Sure It's Safe To Ship.</h3>

<p align="center">
  <a href="https://ziploom.dev/?utm_source=github">Website</a> ·
  <a href="https://docs.ziploom.dev">Docs</a> ·
  <a href="https://ziploom.dev/tools?utm_source=github">Free tools</a> ·
  <a href="https://x.com/ziploom_dev">X</a>
</p>

---

Cursor, Copilot, Claude and ChatGPT write code fast. They also leave the same holes again and again: keys pasted into the source, database tables anyone can read, pages that never check who is asking, packages with known flaws.

ZipLoom checks the code before it goes live, explains each problem in plain English with the fix, then deploys to hosting you own and keeps watching the live app.

### What's here

| Repository | What it is |
|---|---|
| [scan-action](https://github.com/ziploom-dev/scan-action) | The ZipLoom GitHub Action. It scans the exact commit being built and fails the job when a finding meets the level you set. |

```yaml
- uses: ziploom-dev/scan-action@v2
  with:
    api-key: ${{ secrets.ZIPLOOM_API_KEY }}
    project-id: <your ZipLoom project id>
    fail-on: high
```

### Try it without an account

Run a free security check on any live site, no account needed: **[ziploom.dev/tools/quick-scan](https://ziploom.dev/tools/quick-scan?utm_source=github)**. It checks security headers, email security, exposed source maps, CORS and more in seconds.

### Report a security issue

Email **security@ziploom.dev**. Please don't open a public issue for it.
