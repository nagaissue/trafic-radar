# CLAUDE.md

このファイルは、Claude Code がこのリポジトリで作業する際のガイドである。

## 共通ガイドライン

@AGENTS.md
@AI_POLICY.md

- チャット履歴（作業内容・確認事項）は `HANDOVER.md` の「変更履歴」に日付見出し（`### YYYY-MM-DD`）で追記する。
- コミットメッセージと Issue は Conventional Commits に従う（例: `docs: ...`, `feat: ...`, `fix: ...`）。既存コミットは日本語の説明文を使っている。

## プロジェクト概要

trafic-radar は、北海道の公共交通の運行情報（GTFS / GTFS-Realtime）を取得・集約し、路線ごとの遅延・運休状況を一覧表示する Web アプリケーション。

**現状は設計段階で、アプリケーションコードはまだ存在しない。** ビルド・テスト・lint のコマンドもない。リポジトリはドキュメントのみで構成される。

## ドキュメント構成

| ファイル | 役割 |
| --- | --- |
| `README.md` | `README.alpha.md` へのリンクのみ |
| `README.alpha.md` | 設計書の本体。MVP範囲、ユーザーストーリー、機能要件（FR-01〜FR-06）、非機能要件、システム構成、技術基準、開発順を定める |
| `GLOSSARY.md` | 用語集。用語は昇順に並べ、`README.alpha.md` に登場する用語のみを載せる（全角の「．」「，」を使う） |
| `HANDOVER.md` | 引継ぎ資料・作業履歴 |
| `AGENTS.md` | AIエージェント共通のガイドライン。`GEMINI.md` と `.github/copilot-instructions.md` はこれを参照するだけ |
| `AI_POLICY.md` | AI支援ツール利用時の方針 |
| `.agents/skills/grill-me/` | 計画・設計を質問攻めで詰めるスキル（`skills-lock.json` で管理、出典 mattpocock/skills） |

設計書を変更したら、`GLOSSARY.md` の用語と整合しているか確認する（設計書から消えた用語は用語集からも削除する）。

## 計画中のアーキテクチャ（README.alpha.md より）

```
GTFS / GTFS-Realtime --定期取得--> Spring Boot --保存--> PostgreSQL
React Webアプリ <--REST API--> Spring Boot
```

- バックエンド: Java 21、Spring Boot 3、Spring Web、Spring Data JPA、Spring Scheduler、GTFS-Realtime Protocol Buffers ライブラリ
- DB: PostgreSQL、Flyway（マイグレーション）
- フロントエンド: React、TypeScript、Vite
- ローカル開発: Docker Compose
- テスト: JUnit 5、Mockito、DB結合テストは Testcontainers

### 実装時に守るべき設計上の制約

- **データがない・判定不能な状態を「通常運行」として扱わない・表示しない。** 状況には必ず取得時刻を併記する。
- 取得・解析に失敗しても、最後に正常取得した情報を保持し、その鮮度を画面で確認できるようにする。
- データ取得 / 運行状況の処理 / API / 画面表示を分離し、外部フィードに接続せずに単体テストできる構成にする。
- MVPの対象は1フィードのみ。認証・通知・地図・複数データソース・本番AWS構築は対象外（MVP後のバックログ）。
- 開発順: フィード取得と解析 → 路線・運行状況の保存 → 運行状況API → 路線一覧画面 → 取得失敗・古いデータの表示とテスト。
