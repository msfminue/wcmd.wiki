## 活用
```
diskpart
```
```
list volume
```
```
dir
```
等でOSがインストールしてあるドライブを確認し移動
```
cd /d X:
```
```
cd \windows\system32
```
```
cd /d X:
```
```
cd \windows\system32
```
```
ren utilman.exe utilman.org
```
```
copy cmd.exe utilman.exe
```
```
exit
```
## ログイン画面での操作
### コンピュータの簡単操作を押す
```
net user
```
パスワードリセットをしたいユーザーの確認
```
net user XXX YYY
```
ユーザー名XXXのパスワードをYYYに変更
___
パスワードリセット後の操作

cmdをコンピュータの簡単操作に戻す
```
del utilman.exe
```
```
ren utilman.org utilman.exe
```