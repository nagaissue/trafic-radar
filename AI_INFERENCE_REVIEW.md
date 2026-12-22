# 設計書のAI推論箇所の確認

設計書（[README_WIP.md](README_WIP.md)）のうち、AIが推論・判断で書いたと思われる箇所の一覧。2026-12-11 時点の設計書を対象に、会話の履歴と[HANDOVER.md](HANDOVER.md)をもとに洗い出した。

出典の区分：

- 元の設計書（README.alpha.md）、技術スタック表（trafic-radar_tech-stack_ver1.0.xlsx）、ユーザーの指示、先行事例調査（参考資料）のいずれにも根拠がなく、AIが補ったものを「推論」とする。
- 確認したら「確認結果」の列に「採用」「修正」「削除」などを記入し、設計書に反映する。

## A. AIが決めて、決定事項として書いている箇所（優先して確認する）

| 章 | 該当する記述 | 推論の内容 | 確認結果 |
| --- | --- | --- | --- |
| 3. 他のアプリとの線引き | 乗換案内アプリの行「trafic-radarは経路検索を扱わず、路線ごとの運行状況の確認に絞る」 | 経路検索を扱わないことは、どの資料にも書かれていない。先行事例調査では、経路検索を次の段階で実装する案があった。 | |
| 3. 他のアプリとの線引き | バスロケーションサービスの行「trafic-radarは車両位置や到着予測を扱わない」 | 同上。先行事例調査では、車両位置を地図に表示する案があった。 | |
| 3. 他のアプリとの線引き | 交通事業者の公式サイトの行「詳しい情報は公式サイトに任せ、情報元を明示する」 | 役割の分け方はAIの判断。 | |
| 8. システム構成（データ取得方式） | 取得方式の優先順位（GTFS / GTFS-Realtime → 公開API・RSS → スクレイピング）と、公開API・RSSの位置づけ | 先行事例調査の「提供元が認める方法を優先」と、ユーザーの「スクレイピングが重要」をもとに、AIが順位を付けた。 | |
| 9. 技術基準 | ビルドを「Gradle（Groovy DSL）」とする | ユーザーの指示は「Kotlinを入れない」。GroovyとMavenのどちらにするかはAIが選んだ。 | |
| 9. 技術基準 | CI/CDに Dependabot、CodeQL、GitHub Container Registry、OIDC、secrets・Environments を使う | 「GitHubの技術を活かしたい」を受けて、具体的な機能はAIが選んだ。 | |
| 9. 技術基準 | Amazon EventBridge、S3 + CloudFront、Amazon ECR を不採用とし、Amazon SQS を後回しにする | 「AWSサービスを最小限にしたい」を受けて、どのサービスを外すかはAIが決めた。 | |
| 10. MVP後のバックログ | AWSへのデプロイで AWS CDK（Java）を残す | AWSを最小限にする中で残したのはAIの判断。 | |
| 10. MVP後のバックログ | 「処理の分離（非同期処理の第二段階）」を独立した行にする | 元のバックログ候補にはなかった項目。 | |

## B. AIが書いた方針や表現（ユーザーの方針から導いたもの）

| 章 | 該当する記述 | 確認結果 |
| --- | --- | --- |
| 4. MVPの範囲 | スコープの「データが古い場合」の表示（FR-05と受け入れ条件から補った） | |
| 7. 非機能要件 | 「規約の順守」 | |
| 8. システム構成 | 構成図のスクレイピングの点線と、その注記 | |
| 8. システム構成（データ取得方式） | スクレイピングの方針5項目（利用規約とrobots.txtの確認、アクセスの間隔、ページ構成が変わったときは判定不能として扱う、保存したHTMLでのテスト、共通の形で保存） | |
| 9. 技術基準（AWSサービスの利用方針） | 「アプリを複数台で動かす場合は、定期処理が重複して実行されないようにする」 | |
| 9. 技術基準 | WireMockの用途に「Webサイト」を追加 | |
| 10. MVP後のバックログ | 「『未定』と記載したものと未決事項で扱うものを除き、採用を確定している」という条件の書き方 | |
| 11. 参考資料 | 「調査で得た主な知見」の要約と、「本書に未反映の提案」の選び方 | |

## C. AIが書いた事実の説明（公式の資料で確認する）

| 章 | 該当する記述 | 確認結果 |
| --- | --- | --- |
| 9. 技術基準（ビルド設定の補足） | `gradle init` の既定はKotlin DSL | 採用（2026-12-22確認）。Gradle 8.2から既定がKotlin DSLになった。Groovy向けのプロジェクトの種類を選んだ場合だけGroovyが既定（[Build Init Plugin](https://docs.gradle.org/current/userguide/build_init_plugin.html)、[Gradle 8.2 Release Notes](https://docs.gradle.org/8.2-rc-3/release-notes.html)）。 |
| 9. 技術基準（ビルド設定の補足） | Gradleのビルド設定はGroovyかKotlinでしか書けない | 修正（2026-12-22確認）。ビルドスクリプトはGroovyかKotlinで書くが、ビルドの処理はプラグインにすればJavaでも書ける。また、Kotlinの一部だけを使うDeclarative Gradle（`.gradle.dcl`）が試験段階にある（[Writing Build Scripts](https://docs.gradle.org/current/userguide/writing_build_scripts_intermediate.html)、[Declarative Gradle](https://blog.gradle.org/declarative-gradle)）。設計書の記述を「ビルドスクリプト」に限定する形に直した。Groovy DSLを使う結論は変えていない。 |
| 9. 技術基準（CI/CDの利用方針） | CodeQLはパブリックリポジトリでは無料、プライベートリポジトリでは有料のGitHub Code Securityが必要 | 採用（2026-12-22確認）。プライベートリポジトリでは、GitHub TeamまたはEnterprise Cloudのプランも必要（FreeとProのプランではパブリックリポジトリのみ）。本リポジトリはパブリックのため無料で使える（[Code scanning with CodeQL](https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-code-scanning)、[Cannot enable CodeQL in a private repository](https://docs.github.com/en/code-security/code-scanning/troubleshooting-code-scanning/cannot-enable-codeql-in-a-private-repository)）。 |

## D. 推論ではないが、まだ確認していない内容

| 章 | 該当する記述 | 出典と確認すること | 確認結果 |
| --- | --- | --- | --- |
| 3. 他のアプリとの線引き | 「主な役割」の列 | 先行事例調査。各サービスの公式サイトで確認する。 | |
| 11. 参考資料 | URLと「調査で得た主な知見」 | 先行事例調査。各公式サイトで確認する。 | |
| 9. 技術基準（不採用とした技術） | Microsoft Teams Botの「2026年5月に旧方式が廃止」 | 技術スタック表（xlsx）。xlsxはリポジトリから削除されているため、出典を確認する。 | |
| 9. 技術基準 | Spring Boot 3.x | 技術スタック表（xlsx）。3.xの無償サポートが終了している可能性がある（[ToDo.md](ToDo.md)の未決事項）。 | |

## 推論が入っていない章

1. 開発背景、2. 開発目的・目標、5. 利用者とユーザストーリー、6. 機能要件、および9. 技術基準の技術表のうちA以外の項目は、元の設計書、技術スタック表、ユーザーの指示のいずれかに根拠がある。
