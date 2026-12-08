# Loom plugins

The official plugin catalog for Telegram for macOS. Telegram reads it from
`https://raw.githubusercontent.com/TelegramMessenger/Loom-plugins/main/` and installs only
what is signed by the Telegram publisher key `telegram-plugins-v1`.

## Layout

| Path | What it holds |
|---|---|
| `sources/<id>/` | A plugin's source: `plugin.json`, `documents/*.loom`, `l10n/*.json`, `assets/`. The folder is named after the plugin id. |
| `packages/<id>/<version>.loomplugin` | Published, signed archives. A published version is never rewritten. |
| `index.json` | The signed catalog: the latest published version of every plugin, with its archive digest. |

Telegram shares a plugin as `plugins/<id>` under the catalog URL; that path is only a link format,
not a folder.

## Publishing

Nobody commits to `packages/` or `index.json` by hand. Publishing runs on the Telegram CI machine,
which holds the private key:

1. Add or change a plugin under `sources/<id>/` and raise `version` in its `plugin.json`.
   A changed source with an already published version is refused.
2. Run the `plugins-publish` job (manual, in the telegrammacos pipeline), or
   `buildbox/plugins-publish.sh` on the CI machine.

The job builds `loom-plugin-publish` from Telegram's own `LoomPlugins` package, so packages and the
index use exactly the format and checks the app uses. For every source it validates the manifest,
budgets and engine version, signs a new archive when `<id>@<version>` is not published yet, rebuilds
and signs `index.json`, verifies the result the way Telegram does, then commits
`Publish <id> <version>, …` and pushes to `main`.

A source may use `${NAME}` placeholders (upper-case names). The CI machine fills them from its own
env file at publish time, so this repository stays free of them. The filled value ends up inside
the public package.

To delist a plugin, delete `packages/<id>/` and run the job again.

## License

MIT, see [LICENSE](LICENSE).
