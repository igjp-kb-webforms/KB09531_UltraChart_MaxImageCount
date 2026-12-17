# UltraChart チャート作成時にできる画像ファイルの最大生成数を指定する方法

UltraChart が作る画像ファイルの最大数を指定するサンプルです。
UltraChart は、描画したチャートを `Chart_連番.拡張子` という名前の画像ファイルとして保存してから表示します。既定では最大 100 個まで作り、それを超えると 1 個目のファイルを上書きします。
このサンプルでは、`DeploymentScenario.ImageURL` の `#SEQNUM(5)` の数字で、最大数を 5 個にしています。

詳しい解説は、KB 記事「[UltraChart – チャート作成時にできる画像ファイルの最大生成数を指定する方法](https://kb.jp.infragistics.com/?p=9531)」を参照してください。

## ポイント

- [WebForm1.aspx.cs](KB9531_UltraChartMaxImageCount_WebApplication1/WebForm1.aspx.cs): `DeploymentScenario.ImageURL` に `ChartImages/Chart_#SEQNUM(5).png` を指定しています。

## 実行方法

Visual Studio でソリューション `KB9531_UltraChartMaxImageCount_WebApplication1.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.8 です。Infragistics の ASP.NET コントロール (バージョン 22.1) がインストールされている必要があります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
