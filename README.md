# PostWayfinder Desk — v1.0.0 正式版

[正式版ZIPをダウンロード](PostWayfinderDesk-v1.0.0.zip) · [SHA-256照合](PostWayfinderDesk-v1.0.0.zip.sha256)

[English](README.en.md) · [MIT License](LICENSE) · [実Chromium CI成功](https://github.com/Masanori-Spec/postwayfinder-desk/actions/runs/52280564570)

**公開資料へのリンク、自分の注釈、検索と引用整理を一つのローカル資料机に。** 日本語を初期表示とし、英語に切り替えられる独立した調査ワークスペースです。v1.0.0は公式Chromiumで全10項目の実ブラウザ受入を完走した初回正式版。合格開発ZIPとアプリ本体・テスト・合成資料の全byte一致を確認しています。

## 最初に：できることとできないこと

このソフトウェアはXのクローン、代替サービス、スクレイパーではありません。**実際のXの本文・記事全文取得、X全体の匿名キーワード検索、個別埋込、実プロフィール取得は提供しません。** 無料・認証不要・利用条件が明確な取得経路を確認できず、X Developer AgreementにもLicensed Materialによる代替/類似サービスの制限があるためです。ログイン要求、保護/削除、閲覧制限を迂回しません。

- 公式の投稿URL、i/article記事URL、プロフィールURLを登録し、自分の見出し・注釈・タグ・フォルダを保存できます。
- 自分が保存したURLと注釈を検索できます。キーワードAND、引用句、種類/フォルダ/タグ/URLハンドル/自己申告状態の絞り込みに対応します。
- 一般公開検索エンジンの site:x.com 外部リンクを準備できます。送信先・送信するqueryを表示し、本人が押した場合だけ外部ページが開きます。検索結果は不完全でX全体・最新性・記事全文を保証せず、アプリには取得しません。
- 公式原典を自分で開けます。閲覧できるか、削除済みか、保護されているかは未確認。ログインが求められる場合があります。利用不可の自己申告マークは付けられます。
- URL由来のハンドルで資料を整理し、原典リンクを開いた操作（閲覧成功ではない）をローカル履歴に残せます。履歴無効化・消去可。
- 引用整理テキスト（原典URL、自筆タイトルと注釈、タグ、自己申告状態）、SHA-256付きworkspace JSONバックアップ、前回状態復元、別タブ競合時の未保存バックアップ/再読込を提供します。
- 合成デモは完全に自作の6件・架空著者・架空記事。検索、記事表示、模擬障害、再試行/取消が体験できます。**実Xデータではなく、保存資料・履歴にも混ざりません。**

## 起動

このZIPを展開し、PostWayfinderDeskディレクトリで実行します。リポジトリの全ソースcheckoutでも可。外部SHA-256 sidecarと内部 RELEASE-MANIFEST.sha256 を用意しています（byte整合であり電子署名ではありません）。

~~~sh
python3 tools/serve.py --port 8764
~~~

Windowsでは Python が事前導入済みなら python tools/serve.py --port 8764 でも可。既存Chromium系ブラウザで http://127.0.0.1:8764/ を開きます。サーバはlocalhost限定。アプリ本体にnpm install、アカウント、APIキー、料金、外部通信は不要です。file:// はES module/WebCrypto/IndexedDBのorigin条件に合わないため非対応。

## 使い方

1. 資料机で自分が持っている直接公式URLを入力。任意の自筆見出し、注釈、タグ、フォルダを記入して保存。URLのquery/fragmentは除去、投稿IDは文字列のまま保持。同じ投稿IDは二重保存しません。
2. 保存資料で「ローカル検索」。例：研究 "色の設計"。対象は自分が保存した資料のみ。検索一致項目も表示します。
3. 「検索の入口」で必要な場合は外部Googleリンクを準備。外部へ送るキーワードを確認し、本人が開きます。秘密・個人情報を検索語に入れないでください。原典も本人が公式サイトを開きます。アクセス要求や閲覧制限を尊重してください。
4. 詳細の注釈・分類を修正し、必要なら「利用不可（自己申告）」と記録。引用整理テキストを出力して他の文書に利用できます。自分の言葉でメモを書き、原典の本文を丸ごと転載しないでください。
5. 設定・復旧からフォルダ作成、バックアップ/復元、履歴設定。復元は本人確認の上現在状態を置換し、前回状態を保持します。競合時に別タブの保存を上書きしません。バックアップに自分の私的注釈が入り得るので、他人と共有する前に確認してください。

## 検証

- Node **48テスト合格**：19種類の非対応URL拒否を含むURL正規化・重複・厳格なmetadata-only schema・フォルダ/タグ/履歴・バックアップhash・競合契約・2,000合成参照の独立検索照合・外部provider完全無効かつfetch 0・合成検索の失敗/再試行/取消・日英7画面の空/登録済み状態・リンクと本文の分離。
- localhost HTTP **11ファイル**の完全byteとMIME、同一制限CSP（script/connect self、frame none）、referrer no-referrer、DNS prefetch禁止headerを確認。
- **実Chromium 151.0.7922.34で10/10項目合格。** 3種類の架空URL登録/正規化/重複拒否、ローカルキーワード・引用句・分類検索、引用整理、本人が選ぶ外部リンクとquery表示、完全合成記事・模擬障害/再試行/取消、クリック履歴無効化・消去、独立hash確認付き別context復元・前回snapshot復旧、実IndexedDB 2タブ競合と未保存backup/再読込が成功。
- 7画面×日英×320/390/768 CSS px＝42/42組で内容幅＝viewport幅、root overflow visible（隠蔽なし）。390pxの14画面アクセシブル名とキー操作を確認。2,000件と50検索の実ブラウザ独立正解照合が50/50（生成/検証38ms・検索総計1248ms、単一合成CI実測で性能保証ではありません）。
- 外部送信0、不意の外部request0、page error0。テストで明示的に操作した架空原典リンク2回もブラウザ内で送信前遮断。実X/Googleページは取得・閲覧していません。
- CI画面画像は取得されましたが人間による目視未実施。物理iPhone、Safari/Firefox、実タッチ、スクリーンリーダー手動評価、実顧客/最大負荷は未検証。実Xの本文・全体検索は**引き続き提供対象外**です。原典/検索外部導線と自分の資料整理が本作の機能範囲です。

実受入JSON証跡 (ZIP: PostWayfinderDesk/docs/evidence/browser-e2e-verified.json) · CI詳細 (ZIP: PostWayfinderDesk/docs/CI-BROWSER-GATE.md) · 合格版とのbyte一致 (ZIP: PostWayfinderDesk/docs/evidence/formal-runtime-match.json)

~~~sh
node --test tests/*.test.js
python3 tools/check_http.py
POSTWAYFINDER_CHROMIUM=/path/to/preinstalled/chromium python3 tests/browser_e2e.py --out ../new-browser-e2e
~~~

最後のコマンドは事前導入済みChromiumとPython Playwrightが必要です。自動導入はしません。公式CIは公開標準 ubuntu-24.04 のみ、timeout20分、contents:read、キャッシュ/有料runner/artifact uploadなし。外部SHAと内部manifestを照合して正確な開発ZIPを展開します。開発版の実Chromium CIは成功済み。正式ZIPを優先してSHA sidecar・全member manifestを照合する正式配布専用CIを再実行できる状態です。旧dev ZIPには自動後退しません。

## 仕様・一次資料

制約と公式資料 (ZIP: PostWayfinderDesk/docs/SCOPE.md) · 設計・検証計画 (ZIP: PostWayfinderDesk/docs/ARCHITECTURE.md) · [CI workflow](.github/workflows/browser-ci.yml)

X Developer Agreement、公式API料金、oEmbed/Articlesの利用範囲、Google site: operatorの制約に従います。アクセス回避をうたう第三者サービス、旧無料agent API、未確認embedは統合しません。これらの機能を後から有効化する場合は、その時点の明示許可と提供元規約、プライバシー、実動作の再確認が必要です。

本アプリはXと提携していません。MIT（自作コード・合成素材のみ、第三者の本文やロゴを含みません）。最大2,000リンク、100フォルダ、履歴300、1タイトル160文字、1注釈2,000文字、タグ12件、バックアップ12MiB。端末データ消去・保存失敗・強制終了などに備えてローカルバックアップを推奨します。
