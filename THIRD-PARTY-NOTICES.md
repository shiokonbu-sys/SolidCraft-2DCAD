# 配布物のライセンス

2DCADの自作コードと付属文書には、同梱の [MITライセンス](LICENSE) が適用されます。第三者の構成要素には各権利者の条件が適用されます。

| 構成要素 | 対象とライセンス表示 |
| --- | --- |
| Node.js | Windows版の `app/node.exe` に対応する著作権表示、ライセンス本文、同梱ライブラリの条件は `app/licenses/Node-LICENSE.txt` に収録しています。[Node.js](https://github.com/nodejs/node/blob/main/LICENSE) |
| Microsoft WebView2 SDK | Windows版に含むSDKのDLL 3点には、SDK 1.0.2903.40に同梱の `app/licenses/WebView2-LICENSE.txt` と `app/licenses/WebView2-NOTICE.txt` が適用されます。描画に使うWebView2 RuntimeはWindows環境のものを使います。[SDK配布元](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.2903.40) |
| SolidCraftプラグインのインターフェース | `plugin.wit` の一部はSolidCraft由来で、上流のMITライセンスが適用されます。原文と著作権表示はソース版の `solidcraft/THIRD-PARTY-NOTICES.txt`、Windows版の `app/licenses/SolidCraft-WIT.txt` にあります。SolidCraft本体は別途導入します。 |

製図機能が参照するJIS・ISO・AWSの各規格票には発行元の権利があります。はめあい公差の計算は ISO 286-1:1988 附属書Aの基本式を用い、JIS B 0401-1:2016 を対象とする既存図面の値に合わせて必要な規格値・例外を適用します。[JISの利用について](https://www.jisc.go.jp/site/index.html)
