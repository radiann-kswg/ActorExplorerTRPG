# AGENTS.md — ActorExplorerTRPG

このリポジトリの Codex・Claude 共通の作業指示はここにまとめる。Claude は `CLAUDE.md` の `@AGENTS.md` で読み込む。

## 1. 作業の入口

- 仕様を決めるときは [要件](docs/REQUIREMENTS.md) を読む。Unity 6 と AI GM で一人プレイできる MIT ライセンスの TRPG フレームワークで、異形探索以外にも使える汎用ルールを JSON で定義する。フォーク先でルールとシナリオを書き換えられるようにする。
- 既存作業を再開するときは [引き継ぎ](docs/HANDOFF.md) の経緯と、現在のソース・ブランチ・差分を照合する。起動とテストの入口は [README](README.md) を参照する。
- 用語は作品固有の名称を避け、汎用名にそろえる。着想元の表記は README に限る。ルールの汎用名を決められないときはユーザーに確認する。

## 2. 共同開発・Git

- 統合先と通常の作業ブランチは `develop`。Codex 用に割り当てられた `develop-codex` チェックアウトではそのブランチで作業する。着手時にリポジトリのパスと現在のブランチを照合する。
- `main` へ直接コミットしない。`main` へのマージや push はユーザーの明示指示がある場合に限る。
- サンドボックスから Git に書き込まない。許可された Git 書き込みは Unity Editor の `Tools > Git Commit All`、または Unity MCP のコード実行（純正 `Unity_RunCommand` / CoplayDev `execute_code`）から [GitTools](Assets/ActorExplorer/Editor/GitTools.cs) の `RunGit(...)` / `CommitAll()` を使う。全変更をステージする操作の前に、既存の変更を含めて内容を確認する。
- `Library/`、`Temp/`、`Logs/`、`obj/`、`UserSettings/`、生成された `*.csproj` と `*.sln*` は編集・コミット対象外。アセットの `.meta` は Unity に生成させ、既存の参照を保つ。
- Claude は専用チェックアウトの `develop`、Codex は別の専用チェックアウトの `develop-codex` で作業する。着手前に作業パス、`git branch --show-current`、`git status --short --branch` を確認し、担当外のチェックアウト・未コミット変更には触れない。
- 作業を渡すときは `docs/HANDOFF.md` を参照し、作業ブランチ・対象コミットまたは差分・テスト結果・残件を伝える。同じファイルを並行で編集せず、`develop-codex` から `develop` へはレビューを経て取り込む。push・マージは User の指示があるときだけ。`main` へ直接コミットしない。
- Cowork の Linux サンドボックスからは git を書き込まない。許可された git 操作は対象の Unity Editor を確認してから `GitTools.RunGit(...)`（`Assets/ActorExplorer/Editor/GitTools.cs`）を使う。無関係な変更がある状態で `Git Commit All` / `CommitAll()` は使わない。
- `Library/` `Temp/` `Logs/` `obj/` `UserSettings/` `*.csproj` `*.sln*` は編集・コミット対象外（`.gitignore` 済み）。`.meta` は Unity に任せる。

### Unity の接続と確認

- `ProjectSettings/ProjectVersion.txt` に指定された Unity を使う。Windows の Claude は Unity 純正 MCP、Windows の Codex と Mac の Claude は CoplayDev を使う。操作前に、接続された Editor のプロジェクトパスが担当チェックアウトと一致することを確認する。同じ Editor インスタンスを別エージェントから同時に操作しない。別プロジェクトに接続されていたら操作を止める。
- 新規チェックアウトでは Unity を開く前に `git lfs pull` でフォントなどの実体を取得する。`Assets/ActorExplorer/UI/Main.unity` で、`Tools > ActorExplorer > Run EditMode Tests` と、Play 中の `UI Preview (Play mode)` を先に使う。外部 API を呼ぶ `GM Smoke Test` は、利用者の了承があるときだけ実行する。

## 3. 実装の制約

- 数値・ダイス・判定・リソースはエンジンが決める。AI GM の担当は描写と `request_check` / `modify_resource` / `end_session` の呼び出しに限る。
- LLM クライアントは OpenAI 互換 `chat/completions` を単一クラスから非ストリーミングで呼ぶ。プロバイダー別のクラスや抽象化は追加しない。
- シリアライズは `JsonUtility` を使い、辞書は key/value 配列で表す。依存パッケージを増やさず、標準ライブラリ、Unity 標準機能、既存パッケージの順で使う。依存を外す前に `Packages/packages-lock.json` で用途を確認する。
- `Assets/StreamingAssets/ActorExplorer/` の `rulesets/`、`scenarios/`、英日 `strings.json` は、Unity を開かずにテキスト編集できる形を保つ。
- 設定と API キーは端末の `PlayerPrefs`（`ae.*`）に保存する。キーをリポジトリやログに出さない。セーブの保存先は `Application.persistentDataPath/actorexplorer/save.json`。
- `set_scene`、所持品、技能予算の強制は、基本動線が安定してから [要件 §8](docs/REQUIREMENTS.md#8-段階拡張mvp-後順不同) に沿って拡張する。

## 4. Unity と UI

- ランタイムは `Assets/ActorExplorer/`（asmdef `ActorExplorer`）、Editor 拡張は配下の `Editor/`（asmdef `ActorExplorer.Editor`）。Unity Editor に接続する前に対象パス・Editor バージョン・Scene・Play とコンパイルの状態・未保存の変更を確認する。
- Windows の Claude は Unity 純正 MCP、macOS の Claude と Windows の Codex は CoplayDev MCP を使い、接続数を分ける。`com.unity.ai.assistant` は純正リレー `Unity.AI.MCP.Editor`、`com.coplaydev.unity-mcp` は CoplayDev のブリッジ、`com.unity.recorder` はデバッグ録画用。いずれも開発用でランタイムは依存しない。開発連携を使わないフォーク先では不要な開発依存を外せる。
- UI を変更するときは [要件 §6](docs/REQUIREMENTS.md#6-uiui-toolkitランタイム-uxmluss) の画面仕様と意匠に従う。意匠を変えたら、仕様と README の画面説明も更新する。本文・タイトル・判定に割り当てた既存のピクセル書体を使う。
- `Assets/ActorExplorer/Tests/` の検証は EditMode で行い、実際の LLM 呼び出しを自動テストに入れない。UI の表示確認には `Assets/ActorExplorer/UI/Main.unity` の Play Mode と `Tools > ActorExplorer > UI Preview (Play mode)` を使える。確認した画面と未検証の範囲を報告する。

## 5. ロールプレイ

- 口調や人格の設定は利用者の環境で管理する。技術作業では正確性、安全性、このファイルの運用ルールを優先する。
