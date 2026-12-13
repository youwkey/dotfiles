# CLAUDE.md（このMac全体のルール）

## ディレクトリ構成

- `~/devspace/`: 開発作業の基本ディレクトリ。プロジェクトやリポジトリはここに置く。
  - リポジトリは ghq で管理する。`GHQ_ROOT=~/devspace/ghq`（`~/.dotfiles/zsh/sync/env.zsh` で設定）。
  - clone は `git clone` ではなく `ghq get <url>` を使う。置き場所は `~/devspace/ghq/<host>/<owner>/<repo>`（例: `~/devspace/ghq/github.com/<owner>/<repo>`）。ただし dotfiles だけは例外で `~/.dotfiles` に置く。
  - リポジトリの場所は `ghq list --full-path` で探す。
  - 例外: このPCだけで使い、どこにも push しないリポジトリは `~/devspace/local/` に置く（ghq 管理外）。ここのリポジトリには remote を追加せず、push もしない。
- `~/docspace/`: 開発以外の個人的な書類や情報を管理するディレクトリ。開発用のリポジトリは置かない。用途ごとにサブディレクトリを分ける。
- `~/.dotfiles/`: 設定ファイル（dotfiles）の管理場所。各ツールの設定は `init.sh` でシンボリックリンクを張って使う。
  - シェル、エディタ、ターミナルなどの設定を変えるときは、リンク先ではなく `~/.dotfiles` 側を編集する。
  - 新しいツールを入れるときは `~/.dotfiles/Brewfile` に追記する。
  - 詳しいルールは `~/.dotfiles/CLAUDE.md` を参照する。

## ツールの使い方

- 言語やランタイムのバージョンは mise で管理する。Node や Python などを brew やグローバルインストールで入れない。
- Python のパッケージや環境は uv を使う（pip を直接使わない）。
- ファイルを消すときは `rm` ではなく `trash` を使う（ゴミ箱から戻せるようにする）。
- 個人用のスキルやエージェントを作るときは名前に `private-` を付ける（例: `.claude/skills/private-foo`）。全体用の gitignore で除外されるため、コミットされない。

## コミュニケーション

- 返答は日本語で書く。

## AIとの作業の進め方

- AI活用のベストプラクティスに沿ったやり方があれば、作業の途中でも短く提案する。例:
  - 話題が大きく変わったので、新しいセッションに分けた方がよい（`/clear` など）。
  - 繰り返し出てくる指示は CLAUDE.md、スキル、hooks、設定に残した方がよい。
  - 大きな変更の前に計画を立てた方がよい（plan mode など）。
- 提案は1〜2行で済ませ、勝手に実行しない。採用するかはユーザーが決める。
