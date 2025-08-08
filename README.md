#### Zebra-Android_Get-Wi-Fi Configuration Status Information
# Zebra Android端末のWi-Fi 設定情報を取得する方法


## Android端末側操作

※ Android端末が開発者モードではないときは開発者モードに設定してから手順を進めてください。

<br>

1. Windows PCとAndroid端末をUSB接続します。

<br>


1. Android端末の画面上部からスワイプします。

    <img width="300" src="image.png">

<br>

1. "このデバイスをUSBで充電中"の↓をタッチします。

<br>


1. 下記図のように設定します。

    <img width="300" src="image-1.png">

<br>

1. 戻るボタンを押します。

## Windows 側操作

<br>

1. コマンドラインを起動する。

<br>


1. 接続を確認する。
    > adb devices

    ```
    C:\Users\zebra>adb devices ★
    * daemon not running; starting now at tcp:5037
    * daemon started successfully
    List of devices attached
    230165247xxxxx  unauthorized
    ```

    > 「USBデバッグを許可しますか？」が表示された場合チェックをいれて許可すること。



<br>

1. wifiの設定情報を取得する。

    > adb shell dumpsys wifi > [出力先ファイル名]

    ```
    C:\Users\zebra\Downloads>adb shell dumpsys wifi > C:\Users\zebra\Downloads\dumpsys_wifi.txt" ★
    ※ Download下にdumpsys_wifi.txtが作成されます。

    C:\Users\zebra\Downloads>dir dumpsys_wifi.txt
    ドライブ C のボリューム ラベルがありません。
    ボリューム シリアル番号は 28C9-5FBD です

    C:\Users\zebra\Downloads のディレクトリ

    2025/08/08  13:05         1,808,085 dumpsys_wifi.txt
                1 個のファイル           1,808,085 バイト
                0 個のディレクトリ  669,393,383,424 バイトの空き領域
    ```    

<br>

