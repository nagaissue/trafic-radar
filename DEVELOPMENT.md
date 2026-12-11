# trafic-radar 開発の進め方

本書は、trafic-radarのアジャイル開発の進め方とスプリントの計画を定める。MVPの範囲、機能要件、技術基準は設計書（[README_WIP.md](README_WIP.md)）に、未決事項は[ToDo.md](ToDo.md)に記載する。

## 1. 進め方の基本

機能を小さく分割し、動作する成果を順次追加する。各作業はユーザストーリーまたは機能要件に紐付け、実装前に受け入れ条件を確認する。

スプリントの期間とレビュー・振り返りの進め方は、[ToDo.md](ToDo.md)の未決事項で決める。

## 2. MVPの開発順

| 順序 | 作業 | 対応する要件 |
| --- | --- | --- |
| 1 | 対象フィードの取得と解析 | FR-01 |
| 2 | 路線情報・運行状況の保存 | FR-02、FR-03 |
| 3 | 運行状況API | FR-04 |
| 4 | 路線一覧画面 | FR-05 |
| 5 | 取得失敗時の処理と、古いデータ・判定不能の表示 | FR-05、FR-06 |

## 3. 完了の基準

- 対応する受け入れ条件を満たしている。
- 変更したロジックに単体テストを追加し、必要な結合テストを実施している。
- 取得に失敗した場合や状況を判定できない場合に、誤って通常運行として扱わず、最後に正常取得したデータを保持している。
- Pull Requestで変更内容と確認結果をレビューでき、GitHub Actionsのテストとビルドが成功している。

## 4. スプリント計画

### スプリント0：着手準備

目的：MVPの開発順1（対象フィードの取得と解析）に着手できる状態にする。

設計より先に本物のデータの形を確認し、DB設計が机上の空論にならないようにする。

#### 1. 環境構築

- [ ] Gitをインストールし、`git` コマンドが使えることを確認する。
- [ ] JDK 21をインストールする。
- [ ] IntelliJ IDEA（または使い慣れたIDE）をセットアップする。
- [ ] Docker Desktopをインストールする（業務用のPCで使う場合は、有料ライセンスが必要か確認する）。
- [ ] Node.js（LTS版）をインストールする。
- [ ] 既存の trafic-radar リポジトリに `backend/` と `frontend/` を作り、モノレポで管理する。

#### 2. 本物のデータを確認する

- [ ] 北海道オープンデータポータルからGTFS（静的）をダウンロードする。GTFS-Realtimeも公開している北海道拓殖バスから始める。
- [ ] データの利用条件（ライセンス、クレジット表記、再配布の可否）を確認する。
- [ ] ZIPを解凍し、`stops.txt`、`routes.txt`、`trips.txt`、`stop_times.txt` などの中身を確認する。
- [ ] GTFS-Realtimeを1回取得し、gtfs-realtime-bindingsで読み取る。
- [ ] GTFS-Realtimeの遅延情報（便の `trip_id` 単位）を、`trips.txt` を使って路線に対応付けられるか確認する（FR-02）。
- [ ] スクレイピングの候補サイト（JR北海道 列車運行情報など）の利用規約とrobots.txtを確認する。
- [ ] DBに保存するデータをメモする。

#### 3. MVPの開発開始前に決める事項を決める

- [ ] [ToDo.md](ToDo.md)の「MVPの開発開始前に決める事項」を決め、設計書に反映する。

#### 4. Docker Composeの環境を作る

- [ ] PostgreSQLのコンテナを起動する `docker-compose.yml` を書く。

#### 5. Spring Bootの雛形を作る

- [ ] Spring Initializrで雛形を作る。「Gradle - Groovy」とJava 21を選び、Spring Bootのバージョンは[ToDo.md](ToDo.md)で決めたものにする。
- [ ] 依存関係はSpring Web、Spring Data JPA、PostgreSQL Driver、Flyway、Validation、Testcontainersとする。Spring SecurityはMVP後の機能のため入れない（入れるとすべてのAPIにログインが必要になる）。
- [ ] PostgreSQLを起動した状態で `.\gradlew bootRun` を実行し、起動を確認する（Spring Data JPAとFlywayを入れているため、DBがないと起動に失敗する）。

#### 6. Reactの雛形を作る

- [ ] `npm create vite@latest` でReact + TypeScriptの雛形を作る。
- [ ] Tailwind CSSとshadcn/uiをセットアップする。
- [ ] 開発中はViteのプロキシで `/api` をSpring Bootに転送する（CORSの設定を不要にする）。
- [ ] ページを1つ表示して動作を確認する。

#### 7. CIを準備する

- [ ] GitHub Actionsで、バックエンドとフロントエンドのビルドとテストを実行する。
- [ ] Dependabotを設定する（Gradleとnpm）。
- [ ] CodeQLを設定する（プライベートリポジトリの場合は有料になるため、リポジトリの公開状態を確認する）。

#### 8. プロダクトバックログを作る

- [ ] GitHub Projectsでカンバンボードを作る。
- [ ] ユーザストーリーをIssueとして書き出す。MVPの範囲とMVP後のバックログを分け、タイトルはConventional Commitsに従う。
- [ ] [ToDo.md](ToDo.md)とIssueの使い分けを決める。

#### 9. ER図を設計する

- [ ] MVPに必要なテーブル（路線、停留所、便、最新の運行状況、データの取得元、取得履歴）を書く。利用者とお気に入りはMVP後の機能、遅延の履歴は運行状況の分析で扱う。
- [ ] ER図はMermaidの `erDiagram` でリポジトリ内に書く。
