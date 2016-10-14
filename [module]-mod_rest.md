## readme

- 來源 : <https://github.com/processone/ejabberd-contrib/tree/master/mod_rest>
- 目前設定可使用的指令 : 請參考 安裝後的設定檔

## rest api 範例

- 基本結構 : `curl -X POST http://{host}:{api-port}/rest -d "{auth} {cmd}"`
   - {host} : xmpp-stg.orbweb.me
   - {port} : 依照 api 對外開口不同，可查設定，目前是 5280
   - {auth} : 這邊在說明中，寫的不是很清楚，也無法看到上線的 spec，目前的確是需要帶入此參數
      - 格式 : --auth {user} {host} {password}
   - {cmd} : 請參考 ./ejabberdctl 的資料


- 取得目前所有連線用戶

    `curl -X POST http://xmpp-stg.orbweb.me:5280/rest -d "--auth admin xmpp-stg.orbweb.me kloudian53774720 connected_users"`

- 取得目前

    `curl -X POST http://xmpp-stg.orbweb.me:5280/rest -d "--auth admin xmpp-stg.orbweb.me kloudian53774720 user_resources 1728 xmpp-stg.orbweb.me"`