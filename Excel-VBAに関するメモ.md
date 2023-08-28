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
Dim wb As Workbook

wb.SaveAs “ファイル名を指定”
```


### ダイアログを表示せずにExcelブックを閉じる

``` vb
Dim wb As Workbook

Application.DisplayAlerts = False
wb.Close
Application.DisplayAlerts = True
```

### コレクションを使う

``` vb
Dim userList As New Collection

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

### 二次元配列をいい感じに操作

``` vb
Dim ri As Long, ci As Long
For ri = 0 To UBound(userArray, 1)
    For ci = 0 To UBound(userArray, 2)
        Msgbox userArray(ri, ci)
    Next ci
Next ri
```

### ひとかたまりのセルを指定する（CurrentRegion）

``` vb
Dim sh As Worksheets
Dim r as Range

For Each r In sh.range(“A1”).CurrentRegion
    Msgbox r.value
next r
```

### 列幅の自動調整

``` vb
Dim sh As Worksheet

sh.Columns(“A:E”).EntireColumn.AutoFit
```

### 罫線の設定（外枠・内枠に実線を引く）

``` vb
Sub 罫線を引く(r As Range)
    With r
        .Borders(xlEdgeTop).LineStyle = xlContinuous
        .Borders(xlEdgeLeft).LineStyle = xlContinuous
        .Borders(xlEdgeRight).LineStyle = xlContinuous
        .Borders(xlEdgeBottom).LineStyle = xlContinuous
        .Borders(xlEdgeVertical).LineStyle = xlContinuous
        .Borders(xlEdgeHorizontal).LineStyle = xlContinuous
    End With
End Sub
```

### ヘッダーっぽくセル書式を設定する

``` vb
Sub ヘッダーの書式を設定(r As Range)
    With r
        .Font.Bold = True ‘太字
        .Interior.Pattern = xlSolid
        .Interior.Color = RGB(226, 239, 218) ‘基本テーマの緑色の一番薄いやつ
    End With
End Sub 
```

### Do Whileによるループ

``` vb
Dim r As Range
Set r = ThisWorkbook.Sheets(“Sheet1”).Range(“B1”)
Dim count As Long
count = 0

Do While r.value <> “ここまで”
    count = count + 1
    Set r = r.offset(1, 0)

    ‘ 無限ループ防止
    If r.Row > 10000 Then Exit Do
Loop
```

### ダイアログのボタンで分岐する

``` vb
Dim returnCode As Long

returnCode = MsgBox(“処理を開始しますか？”, vbInformation + vbYesNoCancel)

If returnCode = vbYes Then
    MsgBox “「はい」が押下されました。”, vbInformation
ElseIf returnCode = vbNo Then
    MsgBox “「いいえ」が押下されました。”, vbInformation
ElseIf returnCode = vbCancel Then
    MsgBox “「キャンセル」が押下されました。”, vbInformation
End If
```

### ダイアログを用いてファイルを開く

``` vb

Dim openFile As Object
```

### セルのテキストから取り消し線を除いたテキストを取得する

``` vb
Function removeStrikeThroughCharacters(r As Range)
  Dim i as Long
  Dim returnText As String
  returnText = “”

  If r.Characters Is Nothing Then
  Else
    For i = 1 To Len(r.Value)
      If r.Characters(i, 1).Font.Strikethrough = False Then
        returnText = returnText & Mid(r.Value, i, 1)
      End If
    Next
  End if
  removeStrikeThroughCharacters = returnText
End Function
```
