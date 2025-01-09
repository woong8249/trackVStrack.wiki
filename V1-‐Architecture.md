## 현재 아키텍처
![Screenshot 2025-01-10 at 0 23 16](https://github.com/user-attachments/assets/5c7a6a55-e0e8-47c2-90d9-369aff18c756)

### 1.  정적 파일 제공
   ```mermaid
   flowchart LR
     A[Client] --> B[Route53]
     B --> C[CloudFront]
     C --> D["S3 (React Build Result)"]
     D --> A
   ```

### 2. API 요청  & 응답
   ```mermaid
   flowchart LR
     A[Client] --> B[Route53]
     B --> C[CloudFront]
     C --> D["API Server in VPC (NestJS in Docker)"]
     D --> A
   ```
### 3. ApiServer 로깅
   ```mermaid
   flowchart LR
     A[API Server] --> B[Interface EndPoint]
     B --> C[CloudWatch]
   ```

### 4. 데이터 수집
1. **로컬 개발 환경**에서 `crawling-server`: `fetch` 스크립트 실행
 => 데이터 수집이후 s3에 json파일로 저장

2. **프로덕션 환경** `db-server`에서 `crawling-server` :`insert` 스크립트 실행
 => s3 object를 읽어 DB에 insert

3. **프로덕션 환경** `db-server`에서 `crawling-server` :`backup` 스크립트 실행
 => DB 데이터를 덤프해 s3에 저장



## 최종 아키텍처
![Screenshot 2025-01-10 at 0 23 16](https://github.com/user-attachments/assets/17869eb0-ad3a-42c2-827f-09f9d72db485)

최종 아키텍처에서는 CloudWatch를 통해 트리거된 Lambda 함수가 자동으로 fetch, insert, backup 작업을 수행해 자동화 될 예정입니다. 
