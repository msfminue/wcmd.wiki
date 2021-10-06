# 基本構文
```
net share
```
共有フォルダの表示

## 応用 管理者で実行
```
md c:\XXX
```
Cドライブ直下にXXXフォルダを作成
```
net share XXX=c:\XXX /grant:everyone,full
```
XXXフォルダを共有する