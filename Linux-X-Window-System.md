
||ランレベル|target|
|-|-|-|
|テキストログイン画面が表示される|3|multi-user.target|
|グラフィカルログイン画面が表示される|5|graphical.target|

### デスクトップ環境による違い

||GNOME|KDE|X Window System|
|-|-|-|-|
|ディスプレイマネージャ|gdm|kdm, sddm|xdm
|ウィンドウマネージャ|metacity, mutter|kwin|twm

#### XWindowに関するコマンド

|コマンド|説明|
|-|-|
|xdpyinfo|Xサーバについての情報を表示する|
|xwininfo|クリックした特定のウィンドウの情報を表示する|
