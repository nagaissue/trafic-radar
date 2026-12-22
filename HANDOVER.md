# HANDOVER.md - trafic-radar 引継ぎ資料

## 変更履歴

## 2026-12-23

- 変更したファイル: `README.md`, `README_WIP.md`（削除）、`DEVELOPMENT.md`, `ToDo.md`, `AI_INFERENCE_REVIEW.md`, `HANDOVER.md`
- 内容: 設計書 `README_WIP.md` の内容を `README.md` にマージし、`README_WIP.md` を削除しました。
  - `README.md` の構成: 見出し「trafic-radar」、設計書の前書き、「ドキュメント一覧」、設計書の1〜11章の順。章番号と本文は変えていません。
  - 「ドキュメント一覧」から `README_WIP.md` の行と、冒頭の README(WIP) へのリンクを削除しました。
  - `DEVELOPMENT.md`、`ToDo.md`、`AI_INFERENCE_REVIEW.md` の設計書へのリンクを `README.md` に書き換えました。過去の記録にある `README_WIP.md` の記載は変えていません。
- 次にやること: 設計書の見出し「アジャイル開発設計書」を `README.md` に残すか決める（今回は「trafic-radar」のみにした）。

## 2026-12-22

- 変更したファイル: `AI_INFERENCE_REVIEW.md`, `README_WIP.md`, `HANDOVER.md`
- 内容: `AI_INFERENCE_REVIEW.md` の C（AI が書いた事実の説明）3件を Gradle と GitHub の公式資料で確認し、確認結果の列に結果と出典を記入しました。
  - `gradle init` の既定が Kotlin DSL であること：採用（Gradle 8.2 から既定が Kotlin DSL）。
  - Gradle のビルド設定は Groovy か Kotlin でしか書けないこと：修正。ビルドの処理はプラグインにすれば Java でも書けるため、`README_WIP.md` 9章「ビルド設定の補足」の記述を「ビルドスクリプト」に限定する形に直しました。Groovy DSL を使う結論は変えていません。
  - CodeQL はプライベートリポジトリでは有料の GitHub Code Security が必要なこと：採用（GitHub Team または Enterprise Cloud のプランも必要。本リポジトリはパブリックのため無料）。
- 次にやること: `AI_INFERENCE_REVIEW.md` の A・B・D を確認する。D の「Spring Boot 3.x」は `ToDo.md` の「Spring Bootのバージョン」と合わせて決める。

## 2026-12-11

- 変更したファイル: `AI_INFERENCE_REVIEW.md`（新規）、`README.md`, `HANDOVER.md`
- 内容: `README_WIP.md` のうち AI が推論・判断で書いたと思われる箇所を洗い出し、`AI_INFERENCE_REVIEW.md` に記録しました。A（AI が決めて決定事項として書いた箇所）、B（AI が書いた方針・表現）、C（AI が書いた事実の説明）、D（推論ではないが未確認の内容）に分け、確認結果を記入する列を設けました。行番号は変わるため、章と記述で場所を示しています。`README.md` のドキュメント一覧にも追加しました。
- 次にやること: `AI_INFERENCE_REVIEW.md` の A から確認し、結果を設計書に反映する。

- 変更したファイル: `GLOSSARY.md`, `HANDOVER.md`
- 内容: `GLOSSARY.md` の Zustand の読み方を「ズスタンド」から「ズースタンド」に修正し、robots.txt の項目を削除しました。

- 変更したファイル: `AGENTS.md`, `HANDOVER.md`
- 内容:
  - `AGENTS.md` の「コミット」に「コミットの単位」を追加しました。行数ではなく変更の目的ごとにコミットを分ける、整形・誤字修正は機能変更と混ぜない、1つの目的なら複数ファイルを1コミットにしてよい、`HANDOVER.md` の記録は作業と同じコミットに含める、各コミットでビルドとテストが通る状態にする、などを明記。
  - `AGENTS.md` の「Conventional Commits」に、1行目は要約、理由や補足は1行あけて本文に書くルールと記入例を追加。

- 変更したファイル: `README.md`, `HANDOVER.md`
- 内容: `README.md` に「ドキュメント一覧」を追加し、README_WIP.md、DEVELOPMENT.md、ToDo.md、GLOSSARY.md、HANDOVER.md、AGENTS.md、CONTRIBUTING.md の概要とリンクを表にしました。CONTRIBUTING.md は中身が空のため「未記入」と記載。
- 次にやること: CONTRIBUTING.md を記入する（または不要なら削除する）。

- 変更したファイル: `DEVELOPMENT.md`（新規）、`README_WIP.md`, `ToDo.md`, `HANDOVER.md`
- 内容:
  - `README_WIP.md` の「10. 開発の進め方」（開発順・完了の基準）を新規ファイル `DEVELOPMENT.md` に移動しました。`README_WIP.md` は全11章になり（「MVP後のバックログ」が10章、「参考資料」が11章）、章の参照を更新し、前書きに `DEVELOPMENT.md` と `ToDo.md` への案内を追加しました。
  - `DEVELOPMENT.md` に「スプリント0：着手準備」を追加しました。ユーザーが共有したやることリストを、設計書との差異を直した形で整理（Git のインストール、既存リポジトリでのモノレポ、データの利用条件と `trips.txt` による対応付けの確認、スクレイピング候補サイトの規約確認、Spring Security を雛形に入れない、Docker Compose を Spring Boot の起動確認より先にする、Vite のプロキシ、CI の準備、MVP 用の ER 図を Mermaid で書く、など）。
  - `ToDo.md` に「Spring Bootのバージョン」と「スプリントの進め方」を追加し、設計書の章番号の参照を更新しました。
- 次にやること: `DEVELOPMENT.md` のスプリント0を進める。チェックリストを完了したときの書き方（`ToDo.md` と同じく取り消し線を引くか）は未決。

- 変更したファイル: `AGENTS.md`, `ToDo.md`, `HANDOVER.md`
- 内容:
  - `AGENTS.md` に「ToDo の管理（ToDo.md）」の節を追加し、`ToDo.md` の各事項は完了したら削除せずに取り消し線（`~~`）を引くルールを明記しました（表の行・チェックリストでの書き方の例つき）。
  - `ToDo.md` の冒頭にあった「決まった事項は本ファイルから削除する」という記述を、新しいルールに合わせて「削除せずに取り消し線を引く」に修正しました。

- 変更したファイル: `ToDo.md`, `README_WIP.md`, `GLOSSARY.md`, `HANDOVER.md`
- 内容:
  - `README_WIP.md` の「11. 未決事項」を、空だった `ToDo.md` に移動しました。`ToDo.md` には、設計書の記入待ちの項目（開発背景、目標、参考資料の確認）もチェックリストとしてまとめました。
  - `README_WIP.md` は全12章になりました（「MVP後のバックログ」が11章、「参考資料」が12章）。未決事項を参照していた箇所は、すべて `ToDo.md` へのリンクに書き換えました。
  - `GLOSSARY.md` に「利用者」を追加（「ユーザー」ではなく「利用者」に統一する方針も記載）。「バックログ」は既に登録済みだったため、設計書での使い方（MVPのスコープ外の機能を「MVP後のバックログ」で管理する）を説明に追記しました。
- 次にやること: `ToDo.md` の未決事項のうち、MVPの開発開始前に決める事項を決める。

- 変更したファイル: `README_WIP.md`, `GLOSSARY.md`, `HANDOVER.md`
- 内容: ユーザーの指示（6点）と、ユーザーが共有した先行事例調査（参考資料）を `README_WIP.md` に反映しました。
  - 「3. プロダクト概要」の内容を「2. 開発目的・目標」へ移して3章を削除。文書の目的の文は章番号なしの前書きに移し、2章に「目標（記入予定）」を追加。
  - 「3. 他のアプリとの線引き」を新設。先行事例調査をもとに、北海道 旅の安全情報、事業者の公式サイト、乗換案内アプリ、バスロケーションサービスとの役割の違いを表にした。
  - 「4. MVPの範囲」の「対象／対象外」を「スコープ／スコープ外」に変更。
  - 「ユーザー」を「利用者」に統一（用語の「ユーザーストーリー」は残した）。
  - 「8. システム構成」に「データ取得方式」を追加。スクレイピングを重要な取得方式と位置づけつつ、提供元が認める方法（GTFS / GTFS-Realtime → 公開API・RSS → スクレイピング）の優先順位と、スクレイピングの方針（利用規約・robots.txt の確認、アクセス間隔、判定不能の扱い、保存した HTML でのテスト）を明記。構成図にスクレイピングを点線で追加。非機能要件に「規約の順守」を追加。
  - 「9. 技術基準」で「CI/CD・テスト」を「テスト」と「CI/CD」に分割。CI/CD は GitHub の機能を優先する方針とし、Dependabot・CodeQL を追加、GitHub Container Registry と OIDC による AWS 認証を MVP 後のデプロイに採用、Amazon ECR を不採用に追加。
  - 「11. 未決事項」に、北海道 旅の安全情報との違い、スクレイピングの扱い、スクレイピングのライブラリ（Jsoup / Playwright for Java）を追加し、対象フィードの候補を記載。
  - 「13. 参考資料」を新設し、先行事例調査の情報源・主な知見・本書に未反映の提案を記録。
  - `GLOSSARY.md`: CodeQL、Dependabot、GitHub Container Registry、Jsoup、OIDC、Playwright for Java、robots.txt、RSS、スクレイピングを追加。
- 次にやること:
  - 「1. 開発背景」と「2. 開発目的・目標」の「目標」を記入する。
  - 「11. 未決事項」の北海道 旅の安全情報との違いを決め、「3. 他のアプリとの線引き」に反映する。
  - 「13. 参考資料」の調査内容（各サービスの機能、GTFS の公開状況など）を公式サイトで確認する。

- 変更したファイル: `README_WIP.md`, `HANDOVER.md`
- 内容: `README_WIP.md` の章立てを変更しました。
  - 「1. 開発背景」を新設（内容は推論せず「（記入予定）」とした）。
  - 「1. 文書の目的」を「2. 開発目的・目標」に改称（本文は変更なし）。
  - 以降の章番号を1つずつ繰り下げ（全12章）、本文中の章参照（「9. 技術基準」「11. 未決事項」「12. MVP後のバックログ」）を更新。
- 次にやること:
  - 「1. 開発背景」の本文を記入する。
  - 「2. 開発目的・目標」の本文は文書の目的（本書が何を定めるか）のままで、見出しと内容が一致していない。「3. プロダクト概要」の「目的」の箇条書きを移すかなど、本文の扱いを決める。

- 変更したファイル: `README_WIP.md`, `GLOSSARY.md`, `HANDOVER.md`
- 内容: 「使用する AWS サービスは最小限にとどめる」というユーザーの方針を反映しました。
  - `README_WIP.md` 8章: 「AWSサービスの利用方針」を追加（アプリ内で実現できる機能は AWS を使わない。定期処理は Spring Scheduler、画面の配信は Spring Boot、処理間の連携は Spring Event）。不採用の技術に Amazon EventBridge と Amazon S3 + CloudFront を追加。
  - `README_WIP.md` 10章: 「MVP後の機能に着手するときに決める事項」を追加し、実行環境（EC2 1台＋Docker Compose か、ECS（Fargate）＋RDS か）、メール通知（SES を使うか）、Amazon SQS の採否を移した。
  - `README_WIP.md` 11章: 通知・処理の分離・AWSデプロイの行から確定扱いだった AWS サービスを外し、未決事項を参照する形にした（AWS CDK（Java）と GitHub Actions は残した）。
  - `GLOSSARY.md`: 不採用にした CloudFront、EventBridge、S3 を削除。Amazon EC2 を追加し、RDS・SES・SQS・ECS の説明を「候補・採否は未決」に修正。
- 次にやること: MVP後にデプロイへ着手する時点で、10章の実行環境を決める。

- 変更したファイル: `README_WIP.md`, `HANDOVER.md`
- 内容: `README_WIP.md` 8章に「ビルド設定の補足」を追加しました。Kotlin を入れず Java 中心で開発する方針、Gradle のビルド設定は Java では書けないため Groovy DSL を使うこと、雛形作成時の注意（Spring Initializr は「Gradle - Groovy」、`gradle init` は `--dsl groovy` を指定）、Maven という選択肢があることを記載。

- 変更したファイル: `README_WIP.md`, `GLOSSARY.md`, `HANDOVER.md`
- 内容: 「技術スタックに Kotlin を入れず、Java オンリーで進める」というユーザーの方針を反映しました。
  - `README_WIP.md` 8章: ビルドを「Gradle（Groovy DSL）」とし、ビルド設定は `build.gradle` で書くと明記。不採用の技術に「Gradle Kotlin DSL」を理由つきで追加。
  - `README_WIP.md` 10章: 未決事項から「Gradle Kotlin DSL」を削除。
  - `GLOSSARY.md`: 不採用技術は載せない方針に合わせて「Gradle Kotlin DSL」を削除し、「Gradle」の説明に Groovy DSL を使う旨を追記。
- 次にやること: プロジェクトの雛形を作るときは、Spring Initializr で「Gradle - Groovy」を選ぶ（`gradle init` の既定は Kotlin DSL のため注意）。

- 変更したファイル: `README_WIP.md`, `HANDOVER.md`
- 内容: `README_WIP.md` を添削しました（技術・機能の採否は変更していません）。
  - 8章の冒頭から、リポジトリに存在しない `trafic-radar_tech-stack_ver1.0.xlsx` への参照を削除し、「本節」を「本章」に修正。
  - Spring Scheduler の用途を「GTFSデータの定期取得」から「対象フィードの定期取得」に修正（GTFS-Realtime も対象のため）。
  - 3章のMVPの対象に「データが古い場合」の表示を追記し、FR-05・受け入れ条件と揃えた。
  - 開発順5の「〜の表示とテスト」を「取得失敗時の処理と、古いデータ・判定不能の表示」に修正（テストは完了の基準により各作業で行うため）。
  - 完了の基準の「不正に通常運行として扱わず」を、取得失敗時と判定不能時の両方を含む表現に修正。
  - 11章の「導入する技術は採用を確定している」に、「未定」と未決事項（PostGIS）を除く旨を追記。
  - 「一つの画面」を「1つの画面」に統一。
- 次にやること: 添削時に指摘した次の3点の判断（`README_WIP.md` は未変更）。
  - Spring Boot 3.x のままでよいか（2026-12 時点では 4.x が最新で、3.x の無償サポートは終了している）。
  - MVP の機能に対して Zustand（選択中の路線）と React Router（画面の切り替え）が必要か。
  - MVP をどこで動かすか（ローカルのみか、何らかの環境に公開するか）を未決事項に加えるか。

## 2026-12-10

- 変更したファイル: `AGENTS.md`, `HANDOVER.md`
- 内容: コミットの Author と Committer のメールアドレスを `noreply@anthropic.com` 固定から、コミットする AI 自身のメールアドレス（`[使用AIのメールアドレス]`）を使う規約に変更しました。
- 変更したファイル: `AGENTS.md`, `HANDOVER.md`
- 内容: `AGENTS.md` に「Conventional Commits」の節を追加し、コミットメッセージと Issue のタイトルを Conventional Commits に従わせる規約（形式、主な種類、互換性のない変更の書き方）を明記しました。
- 変更したファイル: `HANDOVER.md`
- 内容: 旧記録の順序と見出しを整理し、新しい日付を先頭にしました。また、残っていたマージ衝突マーカーと重複した記載を解消しました。
- 次にやること: 必要に応じて各作業日の記録へ、変更したファイルや未完了事項を追記する。
- 変更したファイル: `AGENTS.md`, `HANDOVER.md`
- 内容: コミット時の Author と Committer を `Claude [使用モデル]` ではなく `[使用AI] <noreply@anthropic.com>` に統一する規約へ更新しました。

## 2026-12-02

- 作業内容: Claude Code 向けの `CLAUDE.md` を新規作成。
- 詳細:
  - `AGENTS.md` と `AI_POLICY.md` を取り込み、`HANDOVER.md` への追記と Conventional Commits のルールを明記。
  - リポジトリが設計段階（コード未実装）であること、各ドキュメントの役割、`README.alpha.md` に基づく計画中のアーキテクチャと実装上の制約をまとめた。

## 2026-12-01

### 技術基準の反映

- 作業内容: `trafic-radar_tech-stack_ver1.0.xlsx` の内容を `README.alpha.md` の「技術基準」へ反映。
- 詳細:
  - 確定技術を「MVPで使用する技術」と「MVP後に導入する技術」に分けて記載。
  - 認証・通知・地図・SQS・PostGIS・JR北海道・AWSは MVP 後の導入候補として整理。
  - 検討中（導入時期つき）と不採用（理由つき）の技術を表で追加。
  - JWT、MapLibre GL JS、SES、SQS などが再び `README.alpha.md` に登場するため、`GLOSSARY.md` への追記要否は対応済み。

### プロジェクト概要の確認（Claude Code）

- 対話内容: Java アプリ開発チャットとして、プロジェクト内容をチャットに記録するよう依頼を受けた。
- 作業内容: `README.alpha.md`、`HANDOVER.md`、`GLOSSARY.md`、`AI_POLICY.md`、`AGENTS.md` 等のドキュメントを読み、プロジェクト概要・MVP範囲・技術基準・開発順・未対応事項を要約した。
- 確認事項:
  - ソースコード（Gradle/Spring Boot/Reactのプロジェクト）はまだ存在せず、設計ドキュメントのみの段階。
  - 実行環境の PowerShell で `git` コマンドに PATH が通っていない。

### 設計書の整理（Claude Code）

- 対話内容: `README.alpha.md` の内容を整理するよう依頼を受けた。
- 作業内容: `README.alpha.md` の章立てを11章に再構成。技術・機能の採否は変更していない。
- 詳細:
  - 「処理の流れ」をシステム構成図の直後へ移動し、「技術基準」を独立した章にした（MVPで使用する技術と不採用の技術のみ）。
  - 「MVP後に導入する技術」と「MVP後のバックログ候補」を統合し、バックログごとに導入技術を対応付けた表にした（SQSによる処理の分離を項目として追加）。
  - 「検討中の技術」を「未決事項」の章へ移し、開発開始前に決める事項として対象フィードの選定・取得間隔・鮮度の基準を追加した。
  - PostGISが「MVP後（余力があれば）」と「検討中（必須化）」に重複していた点を、未決事項を参照する形に整理した。
  - 開発順の各作業に対応する機能要件（FR）を明記し、「ユーザ」を「ユーザー」に統一した。

### 用語集の追加（Claude Code）

- 対話内容: `README.alpha.md` の内容から記載するべき用語定義を `GLOSSARY.md` に追加するよう依頼を受けた。
- 作業内容: `GLOSSARY.md` に59語を追加し、既存の10語と合わせて英字（アルファベット順）→日本語（五十音順）で並べ直した。
- 詳細:
  - MVPで使用する技術（Gradle、Spring Web/Data JPA/Scheduler/Event、Docker Compose、Protocol Buffers、TanStack Query、Zustand、Testcontainers、WireMock 等）を追加。
  - MVP後・未決事項の技術（JWT、SQS、SES、MapLibre GL JS、PostGIS、AWS各サービス、Redis、WebSocket、仮想スレッド等）を追加。
  - 設計書固有の概念（鮮度、判定不能、フィード）と開発プロセス用語（ユーザーストーリー、受け入れ条件、バックログ、単体テスト、結合テスト等）を追加。
  - 不採用とした技術（LINE、Teams Bot、Kafka、WebFlux）は追加していない。
  - 既存の PostgreSQL の説明「主要DB候補」を、採用確定に合わせて「メインのデータベース」に修正。

### 用語集の並び順の確認（Claude Code）

- 対話内容: 現在の `GLOSSARY.md` がソートされているか質問を受け、ソート済みであることと並び順の基準を回答した。
- 並び順の基準:
  - 英字の用語を先、日本語の用語を後に並べる。
  - 英字は大文字と小文字を区別しないアルファベット順（例: `GTFS-Realtime` → `gtfs-realtime-bindings`、`React` → `React Router` → `react-map-gl`）。
  - 日本語は読み方の五十音順で、濁点・半濁点は清音と同じに扱う（例: バックログ → 判定不能）。
- 注意点: `sort` コマンドやエディターの行ソートで機械的に並べ替えると、大文字・小文字の区別や漢字の文字コード順によって順序が崩れる。用語を追加するときは上記の基準に合わせて手で挿入する。
- 未対応: 並び順の基準を `GLOSSARY.md` の冒頭に明記するかは未決。

## 2026-10-19

- 作業内容: `GLOSSARY.md` から `README.alpha.md` に含まれない用語を削除。
- 詳細: GTFS-RT、JWT、MapLibre GL JS、SES、SQS、スプリントを削除。

## 2026-10-18

- 作業内容: `README.alpha.md` をアジャイル開発向けの設計書として再構成。
- 詳細:
  - MVPの対象・対象外、ユーザーストーリー、受け入れ条件、機能要件、技術基準、開発順を明確化。
  - 重複した説明、未確定の技術候補、MVPに不要な詳細を整理し、データ鮮度と取得失敗時の扱いを明記。

## 2026-09-14

- 対話内容: アプリ開発要件について、なぜなぜ5段階法の形式で要件の前提・価値・成立条件を掘り下げる質問を開始。
- 確認事項:
  - 現在の構想は、北海道の公共交通情報を集約し、登録路線の遅延をダッシュボード表示・通知するWebアプリ。
  - 主な未確定事項は、最初の利用者、対象地域・事業者、情報の正確性と鮮度の責任範囲、通知の必要性、MVPの範囲。

## 2026-08-28

- 作業内容: `README.pre.md` のアーキテクチャ概要をモダンな3層アーキテクチャ構成（Mermaid図＋各層の責務表）へ更新提案・反映。
- 詳細:
  - Mermaid図に `subgraph` を用い、**クライアント環境 / プレゼンテーション層 / アプリケーション層 / データ層 / 外部連携・通知サービス** の境界と通信フロー（REST API、SQS、バッチ取得）を可視化。
  - 各層の責務・採用技術をまとめた定義表を追加。
