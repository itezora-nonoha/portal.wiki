
## ネットワークに関するコマンド

|コマンド|説明|
|-|-|
|netstat|TCP/UDPのサービスポートの状態、UNIXドメインソケットの状態、ルーティング情報などを表示|
|ping [-c 送信パケット個数] [-i 送信間隔]|ICMPプロトコルを使用し、IPアドレスレベルでの疎通確認を行う|
|traceroute|IPパケットが最終的な宛先ホストにたどり着くまでの経路をトレースして表示|
|tracepath|tracerouteの下位互換。機能が少ない|
|ifconfig|ネットワークインターフェイスに関する確認・設定を行う|
|nmcli|NetworkManagerの制御を行うコマンドラインツール|
|hostname ホスト名|ホスト名を変更する|
|||

### netstatコマンド

|オプション|説明|
|-|-|
|(なし)|TCPポートのLISTEN以外のESTABLISHEDなどの状態と、UNIXドメインソケットの状態を表示|
|-a, --all|すべてのプロトコルを表示（ソケットの接続待ちも含む）
|-l, --listening|接続待ち（LISTEN）のソケットを表示|
|-n, --numeric|ホスト・ポート・ユーザなどの名前を解決せず、数字のアドレスで表示
|-p, --program|ソケット・ポートをオープンしているプログラムのPIDと名前を表示
|-r, --route|ルーティングテーブルを表示
|-s, --statistics|統計情報を表示
|-t, --tcp|TCPソケットを表示
|-u, --udp|UDPソケットを表示
|-x, --unix|UNIXソケットを表示

## ipコマンドとrouteコマンド

|route del default ゲートウェイ [インタフェース名]|デフォルトルートのエントリを削除する|
|route del default|デフォルトルートのエントリを削除する|