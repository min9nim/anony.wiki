### 운영 배포
```sh
/home/ec2-user/deploy.sh
```
<br>

### deploy.sh
```sh
$ cat /home/ec2-user/deploy.sh 
#!/bin/sh
cd dev
cd anony
git stash
git stash drop
git pull
npm run prod-build
```
<br>

### 실행 중인 프로세스 확인
```
$ sudo forever list
info:    Forever processes running
data:        uid  command             script                                            forever pid   id logfile                 uptime         
data:    [0] WoMN /usr/local/bin/node node_modules/nodemon/bin/nodemon.js server/app.js 13602   13608    /root/.forever/WoMN.log 1:11:49:58.956 
```
<br>

### 로그확인
```
$ sudo tail -20  /root/.forever/WoMN.log
TypeError: Cannot read property 'trim' of undefined
    at Object.<anonymous> (/home/ec2-user/dev/anony/server/models/dbConnect.js:15:41)
    at Module._compile (module.js:641:30)
    at Object.Module._extensions..js (module.js:652:10)
    at Module.load (module.js:560:32)
    at tryModuleLoad (module.js:503:12)
    at Function.Module._load (module.js:495:3)
    at Module.require (module.js:585:17)
    at require (internal/module.js:11:18)
    at Object.<anonymous> (/home/ec2-user/dev/anony/server/models/post.js:1:80)
    at Module._compile (module.js:641:30)
    at Object.Module._extensions..js (module.js:652:10)
    at Module.load (module.js:560:32)
    at tryModuleLoad (module.js:503:12)
    at Function.Module._load (module.js:495:3)
    at Module.require (module.js:585:17)
    at require (internal/module.js:11:18)
[nodemon] app crashed - waiting for file changes before starting...
```
<br>

### 참고사항
- 화면소스 변경시 컴파일(`npm run prod-build`) 반드시 필요
- 서버자원만 변경시 컴파일 불필요
- `git pull` 이용해 변경 분 반영시 nodemon 에 의해 자동으로 서버 재시작됨
