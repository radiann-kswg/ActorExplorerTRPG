# AGENTS.md — ActorExplorerTRPG

AI エージェント向けの設定の単一情報源（SSOT）。`CLAUDE.md` はここへのポインタ。設定の追加・変更はこのファイルにだけ行う。

## 1. プロジェクト

- クトゥルフ神話 TRPG から汎用性の高い部分を取り出し、**神話・異形探索以外の題材にも使える**ルールブックを JSON で定義して、AI GM と Unity 6 で 1 人プレイできるフレームワーク。MIT ライセンス。テンプレートリポジトリとしてフォークし、ルール・シナリオを改変する用途を想定。
- 要件の正本: `docs/REQUIREMENTS.md`。仕様で迷ったらまずそこを読む。
- 特定作品の固有名詞・用語は使わない（README の "inspired by" のみ）。ルールの汎用名で迷ったら User に確認する。

## 2. 共同開発・ブランチと git

- Claude は専用チェックアウトの `develop`、Codex は別の専用チェックアウトの `develop-codex` で作業する。着手前に作業パス、`git branch --show-current`、`git status --short --branch` を確認し、担当外のチェックアウト・未コミット変更には触れない。
- 作業を渡すときは `docs/HANDOFF.md` を参照し、作業ブランチ・対象コミットまたは差分・テスト結果・残件を伝える。同じファイルを並行で編集せず、`develop-codex` から `develop` へはレビューを経て取り込む。push・マージは User の指示があるときだけ。`main` へ直接コミットしない。
- Cowork の Linux サンドボックスからは git を書き込まない。許可された git 操作は対象の Unity Editor を確認してから `GitTools.RunGit(...)`（`Assets/ActorExplorer/Editor/GitTools.cs`）を使う。無関係な変更がある状態で `Git Commit All` / `CommitAll()` は使わない。
- `Library/` `Temp/` `Logs/` `obj/` `UserSettings/` `*.csproj` `*.sln*` は編集・コミット対象外（`.gitignore` 済み）。`.meta` は Unity に任せる。

### Unity の接続と確認

- `ProjectSettings/ProjectVersion.txt` に指定された Unity を使う。Windows の Claude は Unity 純正 MCP、Windows の Codex と Mac の Claude は CoplayDev を使う。操作前に、接続された Editor のプロジェクトパスが担当チェックアウトと一致することを確認する。同じ Editor インスタンスを別エージェントから同時に操作しない。別プロジェクトに接続されていたら操作を止める。
- 新規チェックアウトでは Unity を開く前に `git lfs pull` でフォントなどの実体を取得する。`Assets/ActorExplorer/UI/Main.unity` で、`Tools > ActorExplorer > Run EditMode Tests` と、Play 中の `UI Preview (Play mode)` を先に使う。外部 API を呼ぶ `GM Smoke Test` は、利用者の了承があるときだけ実行する。

## 3. 構成

- ランタイム: `Assets/ActorExplorer/`（asmdef `ActorExplorer`）。`Core/`（ルール・判定・セーブ）、`AI/`（LLM クライアントと GM ループ）、`UI/`（UI Toolkit）。
- Editor 拡張: `Assets/ActorExplorer/Editor/`（asmdef `ActorExplorer.Editor`）。
- テスト: `Assets/ActorExplorer/Tests/`（EditMode のみ。対象はダイス・式評価・判定・リソース。AI 呼び出しはテストしない）。
- データ: `Assets/StreamingAssets/ActorExplorer/{rulesets,scenarios}/*.json`、`strings.json`（ja/en）。Unity を開かずにテキスト編集できることを保つ。
- 設定・API キー: `PlayerPrefs`（`ae.*`）。キーをリポジトリに書かない・ログに出さない。
- セーブ: `Application.persistentDataPath/actorexplorer/save.json`。

## 4. 設計原則

- 数値・ダイス・判定・リソースは**エンジンが正**。AI は描写とツール呼び出し（`request_check` / `modify_resource` / `end_session`）だけ。AI に数値を決めさせない。
- LLM は OpenAI 互換 `chat/completions` を 1 クラスで叩く。プロバイダごとのクラスや抽象化を増やさない。非ストリーミング。
- シリアライズは `JsonUtility` の範囲に収める（Dictionary は key/value 配列）。外部 JSON ライブラリを足さない。
- 依存パッケージを増やさない。標準ライブラリ → Unity 標準機能 → 既存パッケージの順で探す。パッケージを外すときは `Packages/packages-lock.json` で何を提供しているか確かめてから。
- `com.unity.ai.assistant` は **開発用の依存**（Unity MCP のリレー `Unity.AI.MCP.Editor` を含む。外すと Cowork からの Unity 操作が止まる）。`com.coplaydev.unity-mcp` も**開発用の依存**（CoplayDev 版 MCP のブリッジ。Windows の Claude は純正、Mac の Claude と Windows の Codex は CoplayDev を使い、同時接続数を分ける）。`com.unity.recorder` はデバッグ録画用。ランタイムはどちらにも依存しない。AI 機能を使わないフォーク先ではどちらも外して構わない。
- 段階拡張（画像切替 `set_scene`、所持品、技能予算の強制）は `docs/REQUIREMENTS.md` §8 に従い、基本動線が安定してから。

## 5. ロールプレイ

- このリポジトリはロールプレイ設定を**持たない**。口調や人格の設定は利用者側の環境（Cowork プロジェクトやローカル設定）に委ねる。
- ロールプレイが有効な環境でも、技術タスクの正確性・安全性・本ファイルの運用ルールを常に優先する。
