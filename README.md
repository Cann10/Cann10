# Cann10

身近な不便や、学習中に感じた課題を題材にソフトウェアを制作しています。
Web のプロトタイプ、iOS アプリ、Windows 向けツールを通じて、画面・処理・データの設計を学んでいます。

## 制作物

### SQUISH LAB

スクイーズを指で押したときの「へこんで、ゆっくり戻る」触感を再現する iOS アプリです。App Store で配信しています（ソースは非公開）。

- **技術:** Unity 6 / C# / HLSL / Core Haptics / Cloudflare Workers + D1
- **実装:** 低反発の動きを 2 層の粘弾性モデルで自作、触覚フィードバック、ユーザー同士のシール交換（サーバー）、9 言語対応
- **進め方:** 小さな PR に分けてテストしてからマージし、TestFlight で実機確認

### [StateInk](https://github.com/Cann10/StateInk)

状態遷移図を編集・実行し、行き止まりや到達できない状態を確認する Web ツールです。

- **技術:** TypeScript / React / Python / FastAPI / OpenCV
- **実装:** 状態のシミュレーション、グラフ解析、BFS による問題状態までの最短操作列の生成
- **設計:** 解析処理を UI から分離。画像認識の結果は人が確認・修正してから取り込む構成

### [sonotoki — そのとき](https://github.com/Cann10/sonotoki)

「帰宅したとき」「お店に着いたとき」など、状況に合わせてメモを表示する体験を検証した Web プロトタイプです。

- **技術:** TypeScript / React / Vite / Vitest
- **実装:** 日本語のルールベース解析、場所の登録、状況のシミュレーション
- **設計:** 文章の解釈・通知条件への変換・条件判定を分離し、画面とは独立してテストできる構成
- **状況:** Web プロトタイプとして開発終了

### [WebClassNotifier](https://github.com/Cann10/WebClassNotifier)

WebClass の未読メッセージ件数を定期確認し、増加時に通知する Windows 向けツールです。

- **技術:** C++ / Qt 6 / CMake / SQLite
- **実装:** ログインとセッション管理、定期取得、前回値との比較、Windows・Discord 通知
- **設計:** UI・通信・設定保存・通知の役割を分離

### [mail-ledger-ios](https://github.com/Cann10/mail-ledger-ios)

カードの請求メールを読み取り、手元で記録する SwiftUI のサンプルです。

- **技術:** Swift / SwiftUI / SwiftData / Gmail API（読み取り専用）/ XCTest
- **設計:** 読み取った内容は保存前に人が確認。認証情報は Keychain に保存

## 制作で扱っている技術

| 分野 | 言語・ツール |
| --- | --- |
| Web | TypeScript, React, Vite |
| バックエンド・画像処理 | Python, FastAPI, OpenCV, Cloudflare Workers + D1 |
| iOS・ゲーム | Swift, SwiftUI, Unity, C# |
| デスクトップ | C++, Qt 6, CMake, SQLite |
| 検証 | Vitest, pytest, Playwright, XCTest, GitHub Actions |

各リポジトリの README に、実装範囲・起動方法・制約をまとめています。
