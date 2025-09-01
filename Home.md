1. **undetected_chromedriver**
   - 일반 크롬 드라이버는 아무래도 봇 감지기에 걸려서 안 되는 듯 하다
   - 트래더리 서버가 불안정해서 그런지, 잘 크롤링하다가도 종종 timeout 발생한다  
   좀 기다리다 로딩안 되면 raise exception 해버리고, 프로세스 다시 돌리자
   - vscode에 `devcontainer.json`이 설정되어 있음. 도커로 디버깅 하자

2. **Google Cloud Build**
   - Integrations - Applications에 `Google Cloud Build`를 설치함
   - master에 push될 때마다 자동적으로 `cloudbuild.yaml`에 따라 작동함
      1. `Dockerfile` 찾아서 이미지 빌드하여 `Google Artifact Registry`에 업로드
      2. 방금 업로드된 해당 도커 이미지를 `Google Cloud Run Job`에 적용

3. **Google Cloud Run Job**
   - 본래는 런타임에 환경변수로 `GOOGLE_CLOUD_PROJECT` 값이 들어와야 하는데, 왜인지 값이 없다.  
   `Google Secret Manager`에 API로 값을 가져오는 것은 포기
   - 그냥 Job 내부 설정으로 `Google Secret Manager`의 값을 환경 변수로 주입하게 구성함
   - `GOOGLE_APPLICATION_CREDENTIALS` 값은 잘 주입 된건지, `Google Firestore` 접근은 잘 됨
   - 실패시 2번 재시도하여 한번 호출에 3번까지 실행
   - 트리거로 `Google Cloud Scheduler` 등록. cron `0,20,40 5,11,17,23 * * *` 설정하여,  
   00시, 06시, 12시, 18시 정산 시간까지 크롤링을 마치도록 함

