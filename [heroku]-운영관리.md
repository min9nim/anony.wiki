### ec2 => heroku 이관시 발생한 오류사항
1. dbConfig.js 파일 위치
1. npm start 스크립트
1. key.pem 못찾는 문제
<br>

### 주소
<https://an0ny.herokuapp.com>
<br>
<br>

### 로그확인
```
heroku logs --tail
```
<br>

### 운영배포
dev 브랜치에서 prod-build
```
npm run prod-build
```
dev 브랜치 커밋
```
git add *
git commit -m prod-build
```
master 브랜치로 가서 dev 머지
```
git checkout master
git merge dev
```
heroku 서버에 앱배포
```
git push heroku master
```
dev 브랜치로 컴백
```
git checkout dev
```
<br>
