#### ec2 => heroku 이관시 발생한 오류사항
1. dbConfig.js 파일 위치
1. npm start 스크립트
1. key.pem 못찾는 문제

#### 주소
https://an0ny.herokuapp.com

#### 로그확인
```
heroku logs --tail
```

#### 운영배포
```
npm run prod-build
git add *
git commit -m prod-build
git checkout master
git merge dev
git push heroku master
git checkout dev
```
dev 브랜치에서 위 절차를 한방에
```
npm run prod-deploy
```


#### 몽고디비 호스팅
mlab.com
keating / alsrn12#$