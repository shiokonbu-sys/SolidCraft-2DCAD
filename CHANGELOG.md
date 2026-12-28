# 変更履歴 / Changelog

## v0.4.0

[リリースノートとファイルの照合方法 / Release notes and checksums](docs/releases/v0.4.0.md)

### 日本語

- 作図や寸法、編集などのコマンドを終了した後、作図領域を右クリックすると画面下に表示されたコマンドをもう一度使えます。

- 画面の「信頼性テスト」で図面のチェック、保存・再読み込み、DXF入出力の22項目を確認し、日本語・英語・簡体字中国語・韓国語で結果を表示できるようにしました。
- 保存形式を1.1に更新しました。旧図面も開けます。DXFでは6種類の寸法の書き出しに対応しました。
- 複数円弧の交点、重心計算、詳細図の切り抜き、ミラー反転、近接した輪郭の分離などで問題が出た28件を修正しました。
- 開発用の幾何耐性テスト113項目がすべて合格しました。位置・長さの最大誤差は約1.14 nm。3,000要素の品質検査と500か所の交点スナップは、開発用PCで試験群を単独実行したときに計約0.37秒でした。
- 円弧を含むR面取りなどは未対応で、今後の検討項目です。外部CAD/CAMでの実測も今後の予定です。試験値は実際の加工精度を保証するものではありません。

### English

- After a tool ends, right-click the canvas in Select mode to start it again. The status bar shows which tool will start.

- The in-app reliability test checks 22 aspects of drawing quality, saving and reopening, and DXF exchange. Results are available in Japanese, English, Simplified Chinese and Korean.
- The native format now uses schema 1.1 and still reads older drawings. DXF export preserves six dimension types.
- We fixed the issues behind 28 failing cases involving arc intersections, centroids, clipping detail views, mirrored arcs and closely spaced contours.
- All 113 development tests for geometry passed. The largest measured position or length error was about 1.14 nm. Checking 3,000 entities and snapping to 500 intersections took about 0.37 seconds in total when the geometry suite ran alone on our development PC.
- Fillets involving arcs remain under consideration. Measurements in external CAD/CAM software are still pending. These results do not establish machining accuracy.
