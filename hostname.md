# 基本コマンド
```
hostname
```
コンピューター名の表示
### 関連
```
wmic computersystem where name="%computername%" call rename name="XXX"
```
コンピューター名をXXXに変更

※管理者権限で実行する事