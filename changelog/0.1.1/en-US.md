# 0.1.1 - 2026-12-10

## Added

- Template releases include a source archive retaining the `OWNER` placeholders. Extract it and run `bash scripts/rename.sh <owner> <name>` to create a plugin; derived repositories continue to publish five-platform plugin packages.

## Changed

- The `/hello` example now lives in `plugin.go`, registering its command directly while retaining recipient configuration and both language catalogs. Simple plugins can keep this single-file structure ([#3](https://github.com/FlanChanXwO/alonabot-plugin-template/pull/3)).
- The template maintains shared coding standards, contribution checks and six maintenance skills. Each CI and release run resolves SDK `@latest` and uses its matching CLI ([#3](https://github.com/FlanChanXwO/alonabot-plugin-template/pull/3), [#4](https://github.com/FlanChanXwO/alonabot-plugin-template/pull/4), [#5](https://github.com/FlanChanXwO/alonabot-plugin-template/pull/5)).
