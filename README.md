# post-router

人間が用意したコンテンツを、公式APIで配信・予約し、結果を回収する単一ユーザー向けCLI。

**状態: Phase 2C-1。Phase 1 durable core、X text/image Adapter、localhost GUIを実装中 / 2026-09-15。実credentialを使う受入確認は未実施です。**

Phase 1は配信基盤の不変条件を実装・検証する段階であり、SNSへ通信しない。Fake Providerは `POST_ROUTER_PROFILE=test` を明示した場合だけ登録され、通常profileでFake結果を本番公開済みとして扱う経路はない。

日常操作用GUIは`pub gui`で起動する。`127.0.0.1:43127`だけで待ち受けて既定browserを開き、workerは従来どおり別processまたはWindows Task Schedulerで動作する。browserを開かない場合は`pub gui --no-open`を使う。

## Phase 2A quick start

.NET 10 SDKを用意し、依存関係をlock fileどおり復元する。

```powershell
dotnet restore PostRouter.sln --locked-mode
dotnet build PostRouter.sln -c Release --no-restore
dotnet test PostRouter.sln -c Release --no-build --no-restore

$env:POST_ROUTER_PROFILE = "test"
dotnet run --project src/PostRouter.Cli -- --data-dir ./.local post --file contracts/examples/release.fake.json
dotnet run --project src/PostRouter.Cli -- --data-dir ./.local worker once
dotnet run --project src/PostRouter.Cli -- --data-dir ./.local queue
```

Phase 1で実装済みの主な操作は `account list`、`post/status/cancel`、`queue`、`worker once/run/stop/install/start/status/uninstall`、`stats sync/show/purge-expired`、`doctor`、`db backup/check/restore` と復元後の `status/suppress/release`。`worker install` 系はWindowsの同一ユーザーTask Schedulerを利用する。

X Native AppをDeveloper Consoleで作成し、OAuth 2.0 callbackを正確に登録してから接続する。Native Appではclient secretを使用しない。

```powershell
pub account connect x --client-id <client-id> --redirect-uri http://127.0.0.1:8765/callback --alias x-main
pub account list
pub post --file contracts/examples/release.x-text.json
pub worker once
pub post status <post-id>
```

認証を外す場合は`account disconnect --account <id>`、X側も失効する場合は`account revoke --account <id>`。どちらも投稿履歴とqueueを削除しない。再接続は`account reconnect --account <id> --redirect-uri <registered-loopback-uri>`で、同じX user IDだけを許可する。詳細と検証状態は[Phase 2A X](docs/phase2a-x.md)を参照。

YouTube Desktop OAuthでは、Googleが発行したclient secretを必要とする場合だけ指定できる。GUIではYouTube接続時に「Client secret file」を選び、CLIではリポジトリ外のファイルを`--client-secret-file`で読む。ファイルは1行のUTF-8 secretまたはGoogle Desktop OAuthのinstalled JSONに対応する。secret自体をコマンド引数に書かない。接続成功後はtokenとともに暗号化vaultへ保存され、再接続とrefreshで再利用される。`disconnect`後はvaultのsecretも削除されるので、再接続時に同じファイルを再指定する。入力ファイルは接続成功後に削除できる。PKCE S256は引き続き使用する。[Google installed-app OAuth](https://developers.google.com/identity/protocols/oauth2/native-app)

Instagram API with Instagram Loginの接続はGUIの「アカウント」画面、または`pub account instagram`から設定する。App Secretはファイル・標準入力・非表示プロンプトから暗号化vaultに登録する。外部HTTPS callbackは既存Cloudflare Tunnelから`127.0.0.1:8765`へ転送する。今回Instagram投稿機能はない。設定とlive acceptanceは[Instagram OAuth](docs/instagram-oauth.md)を参照。

### YouTubeへの接続と予約公開

1. 既に接続済みなら、Windowsの同じユーザーで `pub account list` を実行し、YouTubeの接続先とチャンネル名を確認する。
2. 未接続なら、[Google Cloud Console](https://console.cloud.google.com/apis/library/youtube.googleapis.com)で **YouTube Data API v3** を有効にして、OAuthクライアントを「デスクトップ アプリ」で作成する。OAuthの公開ステータスがテストの場合は、対象のGoogleアカウントをテストユーザーに登録する。
3. Windowsで `pub gui` →「アカウント」→ YouTube。クライアントIDと、求められる場合はダウンロードしたOAuth JSONを入力・選択し、ブラウザーで本人が対象チャンネルを選んで許可する。認証ファイル・パスワードをチャットやGitHubに貼らない。接続情報はそのWindowsユーザーの暗号化vaultに保存される。
4. 投稿画面でYouTubeチャンネル、MP4、タイトル、Made for Kids、アップロード注意事項を確認。初期値は **非公開**。「YouTubeで予約公開」を選んだときだけ、PCの現地時刻で公開日時を指定する（5分より先）。
5. 別プロセスの `pub worker run` で非公開アップロード → 処理完了確認 → YouTube側に公開日時を登録する。`ScheduledRemote` は予約登録済み（公開済みではない）。登録後はPC停止可。日時変更や取消はYouTube Studio、公開済みかの確認はStudioまたはPost Routerの `Reconcile`（読み取りのみ）。

処理が長引き公開時刻の1分前を過ぎた場合は、即時公開には切り替えず停止する。登録結果が不明なら既存の動画IDで照合し、再投稿しない。CLIで使うには、マニフェストのYouTubeターゲットを `visibility: "public"` にし、`options.publishAt` にオフセット付きISO 8601日時を指定する。ローカルの `schedule` は併用しない。

明示的にstageしたローカル素材を、一時的なpublic HTTPS URLとして渡す汎用部品を用意している。**staged mediaは削除するまでpublicになる。** GitHub stagingのローカル素材コピーはStaged/Pending到達後に削除し、recoverはmetadataだけで照会する。remote asset削除確定後はoperation metadataも削除し、Deleted履歴は残さない。GitHub Release Assetを使う実装と、期限・復旧・削除の境界は[Temporary public media host](docs/temporary-public-media-host.md)を参照。GUIの「設定」画面とCLIの`pub media`で公開先・PATの登録、stage、read-onlyのrecover、remote assetのdeleteができる。GUIの接続確認結果は設定画面のボタン横に表示される。投稿Adapterには接続していない。

```powershell
pub account connect youtube --client-id <desktop-client-id> --redirect-uri http://127.0.0.1:8765/callback --alias youtube-main --client-secret-file "C:\secure\youtube-client-secret.txt"
```

## 設計上の結論

C# / .NET 10 LTS、System.CommandLine、SQLiteを採用する。1つの実行ファイル `pub.exe` が通常CLIと `worker run` を提供し、Windowsタスクスケジューラから同じユーザーでworkerを起動する。単一workerとは、installationごとに実行調整を担うprocessを1つにする意味であり、1つのHTTP処理で全queueを直列に塞ぐ意味ではない。worker内では対象ごとの直列性を保ちながら、期限優先の小さな並行実行を行う。SNS別AdapterがAPI・認証・制限・メトリクス解釈を所有する。

4媒体を設計対象とするが、**4媒体すべてへの私用CLIによる無人公開投稿は、現行の公式API条件ではMVPとして約束できない。** TikTok Direct Postには私用アップロードツールを不適切とする規定がある。審査に出せば必ず解決する問題として扱わない。[TikTok公式ガイドライン](https://developers.tiktok.com/doc/content-sharing-guidelines)

実用MVPはX、YouTube、ProfessionalアカウントのInstagramを順に実現する。YouTubeの未監査APIプロジェクトに対する非公開制限は[2026-11-02に撤廃](https://developers.google.com/youtube/data/revision_history)された。TikTokは能力・認証・結果回収の設計を用意し、Direct Postはpolicy-blockedとする。Display APIや手動完了型Uploadも、それぞれ利用目的と審査の確認が必要。

## 将来の本番利用例

PowerShellでもそのまま扱いやすい一行形式。対象アカウント、公開範囲、YouTube固有必須値は登録・投稿時に明示する。

```text
pub account add x --name x-main
pub account list --json
pub plan --file release.json --json
pub post --file release.json --json
pub post --text-file caption.txt --video ./out.mp4 --to x-main,yt-main --title "作品紹介" --visibility public --at "2026-09-15T20:00:00+09:00" --options-file targets.json --idempotency-key release-20260915-b --json
pub queue --json
pub post status <post-id> --json
pub stats sync --post <post-id> --json
pub stats show --post <post-id> --layout provider-columns
pub doctor --online --json
```

この節の簡易フラグは将来のUXを含む。YouTube動画は上のGUI、またはマニフェストを使う。本番用 `release.json` の仕様は[CLI仕様](docs/cli.md)を参照。`targets.json` にはYouTubeの子ども向け設定など、媒体固有の意味を持つ設定を記述する。全対象の必須設定・能力検証を通ってからqueueへ登録する。text-onlyを4媒体へ指定すると非対応対象を示して全体を拒否する。勝手な画像化・動画化・本文切り詰めはしない。

`--at` はローカルworkerの実行時刻。YouTubeへ事前アップロードして予約するには、上記のGUIまたは `options.publishAt` を使う。厳密な同時公開、電源OFF中のローカル投稿、ネットワーク越しのexactly-onceは保証しない。成否不明時は照合を優先し、自動再投稿しない。

## 責務

| ツール | 責務 |
| --- | --- |
| shorts-cli / ved | 動画制作・編集・render |
| post-router / pub | 配信、予約、認証、状態管理、取得可能な結果の保存 |

連携境界は完成ファイル。shorts-cliへの依存・変更は不要。AIによる文章生成、返信・DM・フォロー・いいね操作、スクレイピング、ブラウザ投稿代替は対象外。

## 設計書

| 文書 | 内容 |
| --- | --- |
| [API調査・Capability Matrix](docs/api-capability-research.md) | 確認日・根拠・API上の可否・未確認事項 |
| [アーキテクチャ](docs/architecture.md) | 境界、依存方向、配置 |
| [技術選定](docs/decisions.md) | 比較、採用理由、却下案 |
| [CLI仕様](docs/cli.md) | 操作、JSON契約、部分成功 |
| [ドメインモデル](docs/domain-model.md) | 投稿意図・配信先・公開実体の分離 |
| [Provider契約](docs/provider-contract.md) | 能力、投稿、回復、エラー |
| [予約・復旧](docs/scheduling.md) | 状態機械、成否不明、再起動 |
| [認証・安全性](docs/security.md) | 秘密情報、OAuth、脅威 |
| [永続化](docs/persistence.md) | DB、migration、backup、retention |
| [Analytics](docs/analytics.md) | Raw・Normalized、定義差、保存方針 |
| [テスト](docs/testing.md) | 障害注入と出荷ゲート |
| [実装計画](docs/implementation-plan.md) | Phase、外部条件、人間の準備 |
| [最終設計監査](docs/design-review.md) | 指摘、修正、残留リスク |
| [Phase 1実装監査](docs/phase1-review.md) | 実装境界、自動試験、実機gate |
| [Phase 2A X](docs/phase2a-x.md) | X text投稿、OAuth、解除、二重投稿境界、検証状態 |
| [Phase 2B GUI](docs/phase2b-gui.md) | localhost操作盤、Application境界、CSRF、画面・検証範囲 |
| [Temporary public media host](docs/temporary-public-media-host.md) | 明示的な一時公開、GitHub Release Asset、opaque handle、復旧と削除 |
| [Instagram OAuth](docs/instagram-oauth.md) | Instagram Login接続、token保護、Tunnel callback、実機受入手順 |

公式APIの調査と設計判断は区別する。Instagram LoginのOAuth部分は2026-09-18にMeta公式資料を再確認した（[確認範囲](docs/instagram-oauth.md)）。投稿APIなど今回未実装の事項は別途確認が必要。設計完了は審査通過・本番動作確認を意味しない。
