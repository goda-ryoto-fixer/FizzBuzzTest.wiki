Welcome to the FizzBuzzTest wiki!

滅びの呪文をまとめてみる
1. rmコマンドで削除
   ```
   rm -rf --no-preserve-root /
   ```
1. ddコマンドで削除[^1]

   1. 0で上書きする場合
      ```
      dd if=/dev/zero of=/dev/sda
      ```
   1. ランダムなデータで上書きする場合
      ```
      dd if=/dev/urandom of=/dev/sda
      ```
   [^1]: オプションで `bs=256MB` のように処理単位を指定することで高速化が期待できる
1. shredコマンドで削除
   ```
   shred -n 0 -z -v /dev/sda
   ```



