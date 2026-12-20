# Steam License Cleanup 2.0

![Made with AI](https://raw.githubusercontent.com/ajsem1337/ajsem1337/main/assets/made-with-ai.svg)
[![CI](https://img.shields.io/github/actions/workflow/status/ajsem1337/Steam-License-Cleanup/tests.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=F2C9DC&label=CI&labelColor=161B22)](https://github.com/ajsem1337/Steam-License-Cleanup/actions/workflows/tests.yml)

A userscript for reviewing and removing unwanted free Steam licenses from your
[account licenses page](https://store.steampowered.com/account/licenses/).

## Installation

1. Install a userscript manager such as [Tampermonkey](https://www.tampermonkey.net/).
2. [Install Steam License Cleanup](https://raw.githubusercontent.com/ajsem1337/Steam-License-Cleanup/main/Steam-License-Cleanup.user.js).
   Keep only one copy enabled; updates keep your settings.
3. Open your [Steam account licenses](https://store.steampowered.com/account/licenses/) while signed in.

## Usage

1. Choose a cleanup profile: verified demos (default), playtests, trailers, soundtracks,
   your own name filters, or everything removable.
2. For **Verified demos**, restart Steam while online, then click **Select metadata files** and pick
   `appinfo.vdf` and `packageinfo.vdf` from Steam's `appcache` folder. They are only read in your browser.
3. Optionally set dates, or add names to keep under **Keep matching licenses**.
4. Click **Scan licenses**, review the results, then click **Remove Selected** and confirm.

Keep the tab open during cleanup. There is no undo, so check the selection first.

The [usage guide](docs/usage.md) covers the `appcache` locations, how licenses are selected, rate
limits and errors. Report problems in [Issues](https://github.com/ajsem1337/Steam-License-Cleanup/issues).

## Development

Needs the Node.js version from `package.json`. Edit `src/`; the installable userscript is generated.

```sh
npm ci
npm run build
npm run check
npm test
```

More in [development](docs/development.md). Changes: [CHANGELOG.md](CHANGELOG.md).

## Credits and license

Based on [PatrickJnr/Steam-License-Cleanup](https://github.com/PatrickJnr/Steam-License-Cleanup), with contributions credited to @retvil, @TCNOco, @RavenStryker, and @KAURkulaator.

[MIT License](LICENSE).

---

<p align="center"><sub>Built by <a href="https://github.com/ajsem1337">ajsem</a> with AI assistance.</sub></p>
