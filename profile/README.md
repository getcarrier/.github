<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="carrier-lockup-dark.svg">
  <img alt="Carrier" src="carrier-lockup-light.svg" width="324" height="36">
</picture>
</p>

Carrier is a framework for bulletin board systems in PHP 8.5, and a working board built on it. One process serves telnet, SSH, rlogin and a browser terminal at the same time, so a caller on SyncTERM can chat with one in Chrome.

<p><img alt="A tour of the board: matrix, main menu, messages, editor, doors, teleconference, amber theme" src="https://raw.githubusercontent.com/getcarrier/carrier/main/docs/images/tour.gif" width="640"></p>

```bash
composer create-project carrier/app my-board
cd my-board
php carrier serve
```

Then call in with `telnet localhost 2323`, `ssh -p 2222 new@localhost` or <http://localhost:8080>. The first account you apply for becomes the sysop.

| Repository | |
|---|---|
| [carrier](https://github.com/getcarrier/carrier) | The monorepo: framework, kits, starter project, docs and tests. Issues and pull requests go here. |
| [framework](https://github.com/getcarrier/framework) | `carrier/framework`, split from the monorepo. Read-only. |
| [app](https://github.com/getcarrier/app) | `carrier/app`, the starter project, split from the monorepo. Read-only. |

[Getting started](https://github.com/getcarrier/carrier/blob/main/docs/getting-started.md) · [Documentation](https://github.com/getcarrier/carrier/tree/main/docs) · MIT licensed
