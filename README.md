# Cann10

個人開発で、iPhone アプリの企画・実装から App Store での公開、公開後のアップデートまで取り組んでいます。

## SQUISH LAB — 公開・運営中の iPhone アプリ

App Storeで累計約8,500ダウンロード（2026年12月18日時点）

指で押した場所がへこんで、離すとゆっくり戻るスクイーズの感触を再現するアプリです。個人で開発・公開し、広告とアプリ内課金を導入して収益化しています。

- **触感の実装:** 低反発の動きを2層の粘弾性モデルで再現し、押す動きに合わせて音と振動を変えています（Unity 6 / C# / HLSL / Core Haptics）。
- **交換機能の設計:** アカウント登録やチャットなしで交換できるように、通常の進行は端末に保存し、交換に必要なデータのみをサーバーで扱う構成にしました（Cloudflare Workers / D1）。
- **公開後の開発:** 変更を小さな PR に分けて検証し、TestFlight で動作を確認してから配信しています。

[App Store](https://apps.apple.com/us/app/squish-lab-squishy-toy-asmr/id6819909042) · [サポートページ](https://cann10.github.io/squishlab-site/) · [交換機能の設計](docs/squish-lab.md)  
アプリのソースコードは非公開です。

## StateInk — 状態遷移図を実行・検証する Web アプリ

授業で描いた状態遷移図を手作業で追うのが大変だったことから、図を動かし、どの操作で行き止まりになるか確かめられるツールを作りました。解析を画面から分離し、幅優先探索で問題までの最短操作列を出します。写真から読み取った図は、自動確定せず、人が確認・修正してから取り込みます。

[デモを試す](https://state-ink.vercel.app/) · [公開コード・設計・テスト](https://github.com/Cann10/StateInk)

デモは「サンプルを試す」→「問題を再現」→「この候補を追加」の順です。自動販売機の「売り切れ」で止まる問題と、修正後に「待機」へ戻れることを確認できます。

## その他の制作物

- [WebClassNotifier](https://github.com/Cann10/WebClassNotifier) — WebClass の未読件数の増加を Windows と Discord に通知するツール（C++ / Qt 6 / SQLite）。
- [mail-ledger-ios](https://github.com/Cann10/mail-ledger-ios) — 読み取り専用の Gmail 連携と、保存前の確認フローを備えた SwiftUI サンプル。
- [sonotoki（そのとき）](https://github.com/Cann10/sonotoki) — 帰宅などの状況に応じたメモ表示を、画面上のシミュレーションで検証した Web プロトタイプ。
