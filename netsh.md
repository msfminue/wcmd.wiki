# 基本構文
```
netsh
```

## 活用
```
netsh wlan disconnect
```
Wi-Fiを切断する
```
netsh wlan show interface
```
接続している無線LANを確認する
```
netsh wlan show profiles
```
接続したことのあるSSIDの一覧を表示する
```
netsh wlan show profiles name="SSID" key=clear
```
"SSID"のネットワーク詳細をパスワード含めて表示する