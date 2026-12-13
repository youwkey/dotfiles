# CLAUDE.md

macOS 用の dotfiles。`$HOME/.dotfiles` に clone し、`init.sh` でシンボリックリンクを張って使う。

## 注意点

- 各設定ファイルはシンボリックリンク経由で参照されているため、編集は即座に現在の環境へ反映される。
- `zsh/p10k.zsh` は `p10k configure` の生成物。手で編集しない。
- マシン固有・秘匿情報は `*.local.zsh` や `wezterm/local_config/` に置く（`.gitignore` 済み）。コミットしない。

## 新しいツールを追加するとき

1. `Brewfile` に追記する。
2. 設定ディレクトリをリポジトリ直下に作る（例: `yazi/`）。
3. `init.sh` に `ln -sfn` を追加する。置き場所は原則 `$XDG_CONFIG_HOME`（`zsh/sync/env.zsh` で定義）。

## zsh の構成

sheldon（`zsh/plugins.toml`）で読み込む。

- `zsh/sync/*.zsh`: 起動時に即時読み込み（環境変数、alias、関数など）
- `zsh/defer/*.zsh`: zsh-defer で遅延読み込み（補完、キーバインドなど）

## コミット

`git/hooks/commit-msg` がプレフィックスを強制する。`<prefix>: <message>` の形式で、prefix は
`feat` / `fix` / `docs` / `refactor` / `update` / `perf` / `test` / `setup` / `chore` のいずれか。
