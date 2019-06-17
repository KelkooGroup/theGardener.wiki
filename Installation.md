**DISCLAIMER**: this procedure help to install on a local workstation the application theGardener to be able test this project. This procedure will be replaced by proper process to use it in production : the goal of the milestone [M4 Packaging](https://github.com/KelkooGroup/theGardener/milestone/3) is to provide an easy way deploy a packaged version of this application.

## Requirements 

| Command       |     Version     |
| :------------ | :-------------: |
| git           |     >= 2.20.0        |
| java          |     >= 1.8.0        |
| sbt           |   > 1.3         |
| npm           |      >= 6.5.0   |
| mysql         |     ~ 8.0.?     |

## Prepare 

### Dababase

Create a database on mysql called 'thegardener'.

### Data

Create an empty directory to store project source '~/theGardener_git_install_data/'

### Application.conf

Add a local-config/application.local.conf :
```
include "application.conf"

db.default.driver=com.mysql.cj.jdbc.Driver
db.default.url="jdbc:mysql://localhost:3306/thegardener?autoReconnect=true&useSSL=false&characterEncoding=utf8&useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC"
db.default.username=root
db.default.password="5xdKVmt7guHMAcrd*"

projects.root.directory = "~/theGardener_git_install_data/"
projects.synchronize.interval = 86400
projects.synchronize.initial.delay = 10
```



## Start 


## Use 