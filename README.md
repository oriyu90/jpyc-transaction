# Campus JPYC

Polygon上のJPYCを利用する独立店舗向けの顧客Web。店舗の公開登録JSONと別経路で確認した指紋による登録、P256署名付き注文QRの照合、MetaMaskでの本人承認・EIP-712署名、店舗への返却コードを提供します。

- 顧客： https://jpyc-transaction.pages.dev/
- 店舗初回設定（公開情報のみ）： https://jpyc-transaction.pages.dev/setup.html

ブラウザは送金や支払い確定を行いません。店舗側の署名発行・受取先・POLスポンサー・永続台帳の構成、認証された運用が必要です。実資金や秘密鍵をこのサイトに登録しないでください。物理端末・実決済は未検証です。中央決済サーバ不要の設計で、店舗独立運用を想定します。

静的配布の対象は public/ の4ファイルです。QR検出にはApache-2.0ライセンスのjsQR 1.4.0を含みます（public/LICENSE-jsQR.txt）。
