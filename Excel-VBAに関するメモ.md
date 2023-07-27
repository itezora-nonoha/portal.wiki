### ステータスバーの操作

#### 任意のテキストを表示する

``` vb
Application.StatusBar = “表示したいテキスト”
```

#### ステータスバーを元に戻す

``` vb
Application.StatusBar = False
```

### Excelブックを保存する

``` vb
Dim wb as Workbook

wb.SaveAs “ファイル名を指定”
```


### ダイアログを表示せずにExcelブックを閉じる

``` vb
Dim wb as Workbook

Application.DisplayAlerts = False
wb.Close
Application.DisplayAlerts = True
```

### コレクションを使う

``` vb
Dim userList as New Collection

userList.Add “なまえ”
```

### 二次元配列の操作

``` vb
Sub main()
    Dim userArray As Variant
    userArray = getArray()
End Sub

Function getArray()
    Dim returnArray() As Variant
End Function
```

### ひとかたまりのセルを指定する（CurrentRegion）

``` vb
Dim sh as Worksheets
Dim r as Range

For Each r In sh.range(“A1”).CurrentRegion
    Msgbox r.value
next r
```

### 列幅の自動調整

``` vb
Dim sh as Worksheet

sh.Columns(“A:E”).EntireColumn.AutoFit
```


