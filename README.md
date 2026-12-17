# XamDataGrid – セルクリックでそのセルを選択できるようにする方法

XamDataGrid で、セルをクリックしたときに、そのセルが選択されるようにするサンプルです。
`FieldSettings` の `CellClickAction` を `SelectCell` に設定するだけで実現できます。

詳しい解説は、KB 記事「[XamDataGrid – セルクリックでそのセルを選択できるようにする方法](https://kb.jp.infragistics.com/?p=8486)」を参照してください。

## ポイント

- [MainWindow.xaml](KB8486_SampleApp1/MainWindow.xaml): `XamDataGrid.FieldSettings` の `FieldSettings` で `CellClickAction="SelectCell"` を指定しています。
- [MainWindowViewModel.cs](KB8486_SampleApp1/MainWindowViewModel.cs): グリッドにバインドするサンプルデータ (`People`) を用意しています。

## 実行方法

Visual Studio でソリューション `KB8486_SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは net6.0-windows で、NuGet パッケージ `Infragistics.WPF.DataGrids` 21.2.39 を使います。パッケージの復元には、Infragistics の NuGet フィードが必要です。`dotnet build` でのビルドを確認しています。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
