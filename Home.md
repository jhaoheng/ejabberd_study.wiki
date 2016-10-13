## ENV

- osx 10.11

## DL version

<https://www.process-one.net/en/ejabberd/downloads/>

## module

- update module spec : `ejabberdctl modules_update_specs`
- list module : `ejabberdctl modules_available`
- install module : `ejabberdctl module_install <module>`
- check installed : `ejabberdctl modules_installed`

## check user resource

- `ejabberdctl user_resources [user] [vhost]`
 - [user] : just a name , not full describe name@xmpp , pick up the `name`.
 - [vhost] : it is a `vhost` name