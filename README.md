# worgeen-skills

Marketplace with all of Worgeen's Claude Code plugins. Each plugin lives in its own repository; this repository only lists them.

| Plugin | Repository |
|---|---|
| video-learn | [Worgeen/video-learn](https://github.com/Worgeen/video-learn) |
| context-dashboard | [Worgeen/context-dashboard](https://github.com/Worgeen/context-dashboard) |
| scraping-detalhado | [Worgeen/scraping-detalhado](https://github.com/Worgeen/scraping-detalhado) |
| raiz-de-conhecimento | [Worgeen/raiz-de-conhecimento](https://github.com/Worgeen/raiz-de-conhecimento) |

## Install (once per computer)

```
/plugin marketplace add Worgeen/worgeen-skills
/plugin install video-learn@worgeen-skills
/plugin install context-dashboard@worgeen-skills
/plugin install scraping-detalhado@worgeen-skills
/plugin install raiz-de-conhecimento@worgeen-skills
```

Then turn on auto-update: `/plugin` → **Marketplaces** → `worgeen-skills` → enable auto-update.

## Install in the Claude app (syncs with your account)

1. Open **Customize → Plugins → Add → Add marketplace**.
2. Enter `Worgeen/worgeen-skills`.
3. Add the plugins that you want.

Use one way for each plugin: the app or the commands above, not both.

## Release a new version of a plugin

1. In the plugin's repository, increase `"version"` in `.claude-plugin/plugin.json`. Without a new version number, other computers do not update.
2. Commit and push the plugin's repository.

## Add a new plugin

Add one entry to `plugins` in `.claude-plugin/marketplace.json`:

```json
{ "name": "<plugin-name>", "source": { "source": "url", "url": "https://github.com/Worgeen/<repo>.git" } }
```
