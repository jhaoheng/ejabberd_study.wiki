針對每個註冊用戶
判斷該用戶是否註冊、登入
無法判斷用戶到底從哪些裝置登入

ex : 
- user_1
 - login from android
 - login from ios
 - login from browser

只能根據 post message 判斷該用戶是否可以收到訊息
https://github.com/processone/ejabberd-contrib/tree/master/mod_rest

> This is an ejabberd module that adds an HTTP handler that allows HTTP
clients to literally post arbitrary message stanzas to ejabberd. Those
stanzas then get shoved through ejabberd's router just like any other
stanza.