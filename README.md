# 福くる！お年玉スロット v1.1.1 Web
iPad・iPhone・PC向けの静的Webアプリです。v1.1.1の抽選ロジック・設定・1.7秒の結果待機を維持しています。

## GitHub → Vercel（初回）
1. ZIPを解凍。GitHubに新規リポジトリ（Private推奨）を作成する。
2. 解凍フォルダの中身をリポジトリ直下に登録する。publicフォルダは必ずフォルダのまま配置する。
3. https://vercel.com/new からGitHubリポジトリをImport。
4. Framework Preset: Other、Root Directory: リポジトリ直下、Build Command: 空欄（Override）、Output Directory: public。vercel.jsonにも設定済み。環境変数・DB不要。
5. Deploy。発行されたProduction URLをiPadのSafariで開く（Preview URLではなく同じProduction URLを使い続ける）。

## iPadで使う
Safariの共有メニュー → ホーム画面に追加 → 「ウェブアプリとして開く」（設定項目がある場合）→ 追加。
アイコンから本アプリを起動し、設定を行う。Safariとホーム画面版で保存領域が異なる場合があるので、ホーム画面版を使う場合は追加後に設定するのがおすすめ。

## v1.1 / v1.1.1からの引継ぎ
元のHTMLで設定画面から「設定を書き出す」。JSONをAirDrop、iCloud Drive等でiPadに渡す。
公開版を起動し、設定画面の「設定を読み込む」→ JSON選択 → 保存してスタート。
写真や役・参加者設定は引き継がれるが、ゲーム結果は含まれない。

## 注意
・公開URLはアプリ本体だけを配信。写真や設定はブラウザ内のlocalStorageに保存され、サーバーへ送信しない。
・バックアップJSONには家族写真が含まれるため、GitHub/Vercelに置かない。公開フォルダに写真を置かない。
・公開URLのアクセス制限は実装していない。他人がURLを知っても、その端末の初期設定で開く。
・URLやブラウザを変える、サイトデータを削除する等で設定が見えなくなる可能性がある。バックアップを保管。
・初回表示や再読み込みにはネット接続が必要。オフライン起動は保証しない。
・iPad実機での動作は未検証。音量・写真読み込み・バックアップ復元を本番前に試す。
