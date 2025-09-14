# webhook-store
python 애플리케이션을 이용해 Alert json payload 데이터를 컨테이너에 저장

## Installation
1) 프로젝트 생성
```
$ oc new-project webhook-store
```
2) 애플리케이션 배포
```
oc new-app --name=webhook-store --labels="application=webhook-store-app"  python:3.9-ubi9~https://github.com/alezzandro/webhook-store 
```
3) 서비스 생성
```
oc expose service webhook-store -l application=webhook-store-app --name=webhook-store
```

4) 확인
/tmp/webhook 디렉토리에 생성된 alert 확인
