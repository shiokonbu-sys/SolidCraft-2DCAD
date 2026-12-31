# 変更履歴 / Changelog

## v0.4.3

[リリースノートと配布ファイルの照合 / Release notes and checksums](docs/releases/v0.4.3.md)

### 日本語

- SolidCraftの「2D図面」と「注釈用3D投影図」は表示中のボディだけを初期の作図対象にしました。個別指定や全ボディにも切り替えられます。追加投影と断面図にも同じ指定を使います。
- DXFの尺度を表題欄から推定し、既知の寸法と照合してから実寸に補正できます。推定できないときは手入力できます。
- 自動検図をドラッグで指定した範囲に絞り、最小寸法や種類で候補を選べます。小径穴と隅Rを残す設定と図解HELPを追加しました。
- 水平・垂直・平行・角度・直径寸法の矢印を、自動・内側・外側から選べます。複数の寸法も一括で変更できます。
- 信頼性テストに幾何演算・作図精度の6項目を追加しました。作図結果を別の方法でも検算し、意図的に加えたずれを両方で検出できるか確認します。

### English

- SolidCraft drawings now use visible bodies by default. Pick individual bodies or include them all. The choice also applies to additional views, sections and 3D views for annotation.
- Preview a scale estimated from the DXF title block or enter a ratio manually. Check a known dimension before applying the correction.
- Drag to limit Drawing check to an area. Filter by minimum size or dimension type and keep small holes and corner radii. Illustrated help is available in the panel.
- Select one or more linear, angular or diameter dimensions to place both arrows inside, outside or automatically.
- Six new geometry checks verify the same result in two ways. Each check also tests whether both methods detect a deliberate offset.

## v0.4.2

[リリースノートと配布ファイルの照合 / Release notes and checksums](docs/releases/v0.4.2.md)

### 日本語

- SolidCraft 0.77.0の図面DXFを開けなかった原因は、2DCADがDXF 2000（AC1015）の図面に未対応だったことです。R12・R13・R14・2000・2004・2007・2010を追加し、2013・2018と合わせて9世代のテキストDXFを読み込めます。出力は2018形式です。
- 文字の輪郭に使われる一部のスプラインを読み込み、線種・線幅の復元を改善しました。読込時のエラーや警告は日本語・英語・簡体字中国語・韓国語で表示します。信頼性テストにはDXFの9世代の確認を追加しました。
- 条件の合う用紙DXFでは図枠をレイヤー8へ分離します。自動寸法と自動検図で別形状の同径円や角度が異なる隅Rを区別し、原点の表示切替と中央移動を分けました。
- [寸法線による領域分割や、原点・縮尺・かくれ線・線属性の残課題](docs/dxf-follow-up.md)には今後順次対応します。

### English

- Fixed the AC1015 error when opening DXF 2000 drawings exported by SolidCraft. The importer now supports nine text DXF versions from R12 through 2018. DXF export stays at 2018.
- Improved spline outlines for lettering, line types and line weights. DXF warnings and errors follow the selected language. The reliability test now checks all nine versions.
- Recognized sheet borders move to layer 8. Automatic dimensioning and drawing checks distinguish more equal-diameter circles and corner radii. Showing the origin and centering the view are separate controls.
- We plan to address dimension lines that split extrusion profiles, drawing origins and scales, hidden lines, and remaining display differences in stages.

## v0.4.1

[リリースノートと配布ファイルの照合 / Release notes and checksums](docs/releases/v0.4.1.md)

### 日本語

- 「解析」に交点一致検証を追加しました。交点の座標、3要素以上の最大のズレ、測定原点からの相対座標を確認できます。楕円・楕円弧を含む結果は参考値です。
- 線分の端が円弧に接していても、丸め誤差で「実交点なし」と表示される場合を修正しました。作図中は接点や同時交点を優先し、Tabで個別の交点や端点に切り替えられます。
- 図面原点とXY軸を見やすくし、倍率を保ったまま原点へ移動できるようにしました。
- A4電卓検算の25点と補足4穴で、条件式、連立して座標を求める手順、元の式への代入を順に表示します。4言語に対応し、保存したHTMLでも途中式を開けます。

### English

- Check intersection coordinates and the maximum spread across three or more objects. Set a temporary measurement origin to see relative coordinates. Results involving ellipses or elliptical arcs are estimates.
- Fixed a rounding issue that could hide a valid contact at the end of a line segment touching an arc. Press Tab to cycle through shared intersections, contacts, individual crossings and endpoints.
- Center the drawing on the origin without changing the zoom level.
- For all 25 sample points and four additional hole centers, the A4 calculator guide shows the equations, solves them together and checks the coordinates against the original conditions. The saved HTML sheet includes the same steps in your selected language.

## v0.4.0

[リリースノートとファイルの照合方法 / Release notes and checksums](docs/releases/v0.4.0.md)

### 日本語

- **A4 電卓検算ガイド**　「信頼性テスト」→「電卓で確かめる」で、手順を横に表示しながら作図できます。見本を自動で描くこともできます。25点の表で電卓用の式・理論値と今の図面の実測値を比較し、結果は印刷用HTML、見本はDXFで保存できます。日本語・英語・簡体字中国語・韓国語に対応しています。
- 図面の新規・別名保存やA4検算シートなどの書き出しでは、用途や図面名と日時が入った候補を表示します。Windowsの保存画面に種類を示し、形式に合わない拡張子や予約名をチェックします。上書き保存は元の名前を使います。
- 25点のうち、傾けた楕円の交点3点（P18〜P20）は近似による誤差があるため、実測値を参考表示し、合否には含めません。2DCADでDXFを読み直すと楕円と単独点は省かれます。編集用には元の `.cad2d.json` も残してください。
- `2DCAD.exe` は未署名のため、初回起動時にWindowsのSmartScreenが保護画面を表示することがあります。ZIPを保存したフォルダーでPowerShellを開き、`Get-FileHash -LiteralPath .\2DCAD-Windows.zip -Algorithm SHA256` の値を同じ版のリリースノートと照合してください。入手先が不明な場合や値が違う場合は実行しないでください。ブラウザーだけで試すには、単体の `cad.html` またはソースZIP内の `dist/cad.html` を開きます。

- 作図や寸法、編集などのコマンドを終了した後、作図領域を右クリックすると画面下に表示されたコマンドをもう一度使えます。

- 画面の「信頼性テスト」で図面のチェック、保存・再読み込み、DXF入出力の22項目を確認し、日本語・英語・簡体字中国語・韓国語で結果を表示できるようにしました。
- 保存形式を1.1に更新しました。旧図面も開けます。DXFでは6種類の寸法の書き出しに対応しました。
- 複数円弧の交点、重心計算、詳細図の切り抜き、ミラー反転、近接した輪郭の分離などで問題が出た28件を修正しました。
- 開発用の幾何耐性テスト113項目がすべて合格しました。位置・長さの最大誤差は約1.14 nm。3,000要素の品質検査と500か所の交点スナップは、開発用PCで試験群を単独実行したときに計約0.37秒でした。
- 円弧を含むR面取りなどは未対応で、今後の検討項目です。外部CAD/CAMでの実測も今後の予定です。試験値は実際の加工精度を保証するものではありません。

### English

- **A4 calculator guide** — Choose **Check with a calculator** in the reliability test. Follow the steps beside your drawing or generate the sample. Compare formulas and expected coordinates with measurements at 25 points. Save the results as a printable HTML sheet or the sample as DXF. The guide supports Japanese, English, Simplified Chinese and Korean.
- New drawings, Save As and exports such as the A4 sheet now suggest a descriptive name with the local date and time. Windows shows the file type and checks extensions and reserved names. Saving an existing drawing keeps its original name.
- Three ellipse intersections (P18–P20) are approximate. Their measured errors are shown for reference and excluded from the pass count. The 2DCAD DXF importer skips ellipses and standalone points. Keep the original `.cad2d.json` for editing.
- Windows SmartScreen may warn on the first launch because `2DCAD.exe` is unsigned. Run `Get-FileHash -LiteralPath .\2DCAD-Windows.zip -Algorithm SHA256` in PowerShell in the download folder and compare the ZIP hash with the release notes for this version. If the source is unknown or the hash differs, do not run it. To try the app in a browser, open `cad.html` or `dist/cad.html` from the source ZIP.

- After a tool ends, right-click the canvas in Select mode to start it again. The status bar shows which tool will start.

- The in-app reliability test checks 22 aspects of drawing quality, saving and reopening, and DXF exchange. Results are available in Japanese, English, Simplified Chinese and Korean.
- The native format now uses schema 1.1 and still reads older drawings. DXF export preserves six dimension types.
- We fixed the issues behind 28 failing cases involving arc intersections, centroids, clipping detail views, mirrored arcs and closely spaced contours.
- All 113 development tests for geometry passed. The largest measured position or length error was about 1.14 nm. Checking 3,000 entities and snapping to 500 intersections took about 0.37 seconds in total when the geometry suite ran alone on our development PC.
- Fillets involving arcs remain under consideration. Measurements in external CAD/CAM software are still pending. These results do not establish machining accuracy.
