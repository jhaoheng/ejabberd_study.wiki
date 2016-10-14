## ENV(osx 10.11)

- 預設安裝路徑 : `/Application/ejabberd-xx.xx/`

## 第一次下載需

### 連接控制台-系統偏好設定

> 設定完畢開啟控制台:系統偏好設定，可看到 ejabberd

```
$ sudo -s
$ cd /Library/PreferencePanes
$ ln -s $HOME/Library/PreferencePanes/ejabberd.prefPane
```

- 啟動 : 至控制台啟動
	- troubleshoot : 無法啟動，請檢查是否某些 port 端被佔用

### 初始化模組規格
> 進入 `/ejabberd-xx.xx/bin/`，可看到指令 ejabberdctl，輸入 ejabberdctl 可查詢所有指令

- update module spec : ejabberdctl modules_update_specs
- list module : ejabberdctl modules_available
- install module : ejabberdctl module_install <module>
- check installed : ejabberdctl modules_installed