**DISCLAIMER**: this procedure help to install on a local workstation the application theGardener to be able test this project. This procedure will be replaced by proper process to use it in production : the goal of the milestone [M4 Packaging](https://github.com/KelkooGroup/theGardener/milestone/3) is to provide an easy way deploy a packaged version of this application.

## Requirements 

| Requirement       |     Version     |      Purpose     | 
| :------------     | :-------------: | :------------ |
| git               |     >= 2.20.0   | get the sources |
| java              |     >= 1.8.0    | run sbt and scala as theGardener run over Play/Scala  |
| sbt               |   > 1.3         | get Scala dependencies and run the Play server  |
| npm               |      >= 6.5.0   | get Angular dependencies  |
| ng                |      >= 7.3.8   | angular command line to serve the front end  |
| mysql             |     ~ 8.0.?     | store and serve data |

## Prepare 

We assume we are in the directory ~.

### Get sources and dependencies

```
git clone git@github.com:KelkooGroup/theGardener.git  theGardener
```
=> get sources

```
cd ~/theGardener
sbt compile 
```
=> get Scala dependencies and compile Scala sources

```
cd ~/theGardener/frontend
npm install
```
=> get Angular dependencies under `~/theGardener/frontend/node_modules`


### Init dababase

Create a database on mysql called _thegardener_.

### Data

Create an empty directory to store project source _~/theGardener_git_data_

### Application.conf

Add a local-config/application.local.conf :
```
include "application.conf"

db.default.driver=com.mysql.cj.jdbc.Driver
db.default.url="jdbc:mysql://localhost:3306/thegardener?autoReconnect=true&useSSL=false&characterEncoding=utf8&useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false&serverTimezone=UTC"
db.default.username=root
db.default.password="5xdKVmt7guHMAcrd*"

projects.root.directory = "~/theGardener_git_data/"
projects.synchronize.interval = 86400
projects.synchronize.initial.delay = 10
```



## Start 


## Use 