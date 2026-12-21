# 公開コードの検証記録

2026年12月21日時点で確認したGitHub Actionsの実行記録をまとめています。テストで確認した範囲の結果です。

公開リポジトリでは、コードの説明だけでなく、自動検証の実行結果も確認できます。

| 制作物 | GitHub Actions の実行記録 |
| --- | --- |
| RunTheClaim | [Node.js 22 / 24、単体テスト・npm梱包・ブラウザデモ](https://github.com/Cann10/RunTheClaim/actions/runs/50662699600) |
| StateInk | [フロントエンドのE2E・Pythonのテスト・実際の日本語／英語OCR](https://github.com/Cann10/StateInk/actions/runs/50247381336) |
| WebClassNotifier | [Windows（DPAPIを含む）／Linuxのビルド・テスト](https://github.com/Cann10/WebClassNotifier/actions/runs/50243396729) |
| mail-ledger-ios | [XCTest、シミュレータビルド、実機向けarm64の署名なしビルド](https://github.com/Cann10/mail-ledger-ios/actions/runs/50662739858) |
| sonotoki | [lint・テスト・Webビルド](https://github.com/Cann10/sonotoki/actions/runs/50664785387) |

上記5件のワークフローは確認時点で成功しています。自動テストで扱った範囲の結果であり、未検証の実機動作や実運用を保証するものではありません。


## 関連する検証

- [RunTheClaim：公式Codexの限定実証](https://github.com/Cann10/RunTheClaim/blob/main/docs/codex-pilot.md)
- [RunTheClaim：Windowsのオフライン再検証結果と未対応範囲](https://github.com/Cann10/RunTheClaim/blob/main/docs/windows-native-smoke.md)
- [StateInk：手描き図のOCR回帰テスト（PR #22）](https://github.com/Cann10/StateInk/pull/22)
- [StateInk：最短操作列の実装](https://github.com/Cann10/StateInk/blob/main/src/core/counterexample.ts)
- [StateInk：再現・修正の画面テスト](https://github.com/Cann10/StateInk/blob/main/tests/e2e/editor.spec.ts)
