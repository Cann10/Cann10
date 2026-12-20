# Cann10

個人開発で、iPhone アプリの企画・実装から App Store での公開、公開後のアップデートまで取り組んでいます。

代表作：[SQUISH LAB（設計解説）](docs/squish-lab.md) · [RunTheClaim（すぐ試す）](https://github.com/Cann10/RunTheClaim#すぐ試す) · [StateInk（Webデモ）](https://state-ink.vercel.app/)

**[まいにちアプリ — 9本のアプリをブラウザで体験](https://mainichi-apps.n94gkg5x2s.chatgpt.site)**

公開したアプリの一部機能をWeb上で試せる紹介サイトです。各アプリの体験と実際のApp Storeページをまとめています。

## SQUISH LAB — 公開・運営中の iPhone アプリ

App Storeで累計約9,060ダウンロード（2026年12月21日時点）

[交換機能の設計を図で見る](docs/squish-lab.md) · [App Store](https://apps.apple.com/us/app/squish-lab-squishy-toy-asmr/id6819909042) · [サポートページ](https://cann10.github.io/squishlab-site/)

指で押した場所がへこんで、離すとゆっくり戻るスクイーズの感触を再現するアプリです。個人で開発・公開し、広告とアプリ内課金を導入して収益化しています。

- **触感の実装:** 低反発の動きを2層の粘弾性モデルで再現し、押す動きに合わせて音と振動を変えています（Unity 6 / C# / HLSL / Core Haptics）。
- **交換機能の設計:** アカウント登録やチャットなしで交換できるように、通常の進行は端末に保存し、交換に必要なデータのみをサーバーで扱う構成にしました（Cloudflare Workers / D1）。
- **公開後の開発:** 変更を小さな PR に分けて検証し、TestFlight で動作を確認してから配信しています。

アプリのソースコードは非公開です。

## RunTheClaim — AIの実装報告をテスト結果で照合する開発ツール

[リポジトリ](https://github.com/Cann10/RunTheClaim) · [README](https://github.com/Cann10/RunTheClaim#readme)

AIが「実装できた」と報告しても、動作を確認できていない条件は残ります。申告をテスト結果と照合し、合格・要確認・未確認を分けて表示するツールを作りました。架空の状態遷移図を使い、WindowsのClaude CodeとMacの公式Codexで、それぞれAIによる修正・別セッションの再検証・手元での結果照合を実証しました。

- 実行した条件だけを合格とし、証拠がない条件は保留。
- Node.jsのCLIと、前後の状態遷移図を比較できるブラウザー版を用意。
- [公式Codexの限定実証](https://github.com/Cann10/RunTheClaim/blob/main/docs/codex-pilot.md)では3/3合格。任意プロジェクト全体の自動修復を保証するものではありません。
- [Windowsのオフライン再検証結果](https://github.com/Cann10/RunTheClaim/blob/main/docs/windows-native-smoke.md)：付属デモの動作確認と、別機能 `--connect` の未対応範囲を記録しています。

## StateInk — 状態遷移図を実行・検証する Web アプリ

[デモを試す](https://state-ink.vercel.app/) · [最短操作列の実装](https://github.com/Cann10/StateInk/blob/main/src/core/counterexample.ts) · [再現・修正の画面テスト](https://github.com/Cann10/StateInk/blob/main/tests/e2e/editor.spec.ts) · [リポジトリ](https://github.com/Cann10/StateInk)

授業で描いた状態遷移図を手作業で追うのが大変だったことから、図を動かし、どの操作で行き止まりになるか確かめられるツールを作りました。解析を画面から分離し、幅優先探索で問題までの最短操作列を出します。写真から読み取った図は、自動確定せず、人が確認・修正してから取り込みます。

デモは「サンプルを試す」→「問題を再現」→「この候補を追加」の順です。自動販売機の「売り切れ」で止まる問題と、修正後に「待機」へ戻れることを確認できます。

[手描き図のOCR回帰テストと矢印の向きの制約（PR #22）](https://github.com/Cann10/StateInk/pull/22) · [画面テストと実OCRのCI実行記録](https://github.com/Cann10/StateInk/actions/runs/50237174994)

## その他の制作物

- [WebClassNotifier](https://github.com/Cann10/WebClassNotifier) — WebClass の未読件数の増加を Windows と Discord に通知するツール（C++ / Qt 6 / SQLite）。
- [mail-ledger-ios](https://github.com/Cann10/mail-ledger-ios) — 読み取り専用の Gmail 連携と、保存前の確認フローを備えた SwiftUI サンプル。
- [sonotoki（そのとき）](https://github.com/Cann10/sonotoki) — 帰宅などの状況に応じたメモ表示を、画面上のシミュレーションで検証した Web プロトタイプ。

## 公開コードの検証記録（2026年12月21日確認）

公開リポジトリでは、コードの説明だけでなく、自動検証の実行結果も確認できます。

| 制作物 | GitHub Actions の実行記録 |
| --- | --- |
| RunTheClaim | [Node.js 22 / 24、単体テスト・npm梱包・ブラウザデモ](https://github.com/Cann10/RunTheClaim/actions/runs/50662699600) |
| StateInk | [フロントエンドのE2E・Pythonのテスト・実際の日本語／英語OCR](https://github.com/Cann10/StateInk/actions/runs/50247381336) |
| WebClassNotifier | [Windows（DPAPIを含む）／Linuxのビルド・テスト](https://github.com/Cann10/WebClassNotifier/actions/runs/50243396729) |
| mail-ledger-ios | [XCTest、シミュレータビルド、実機向けarm64の署名なしビルド](https://github.com/Cann10/mail-ledger-ios/actions/runs/50662739858) |
| sonotoki | [lint・テスト・Webビルド](https://github.com/Cann10/sonotoki/actions/runs/50664785387) |

上記5件のワークフローは確認時点で成功しています。自動テストで扱った範囲の結果であり、未検証の実機動作や実運用を保証するものではありません。
