1. **ECR**: `d2r-traderie-tracker-crawler`  
   - 태그를 붙이지 않고 항상 `latest`로 업로드
2. **Lambda**: `D2R-Traderie-Tracker-Crawler`  
   - Python 3.13
   - chrome driver 사용을 위해 도커 컨테이너로 구성
   - 환경 변수로 TRADERIE_ID, TRADERIE_PWD 값이 주입되어 있음
