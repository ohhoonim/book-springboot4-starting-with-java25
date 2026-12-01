# VSCode 도커 확장 설치와 활용

## docker 확장 설치 

- Docker : Microsoft에서 제공하는 docker 확장입니다. (필수)
- Docker DX : Docker를 만든 제작사에서 제공하는 docker 확장입니다 (옵션)

## 실습

### 실습 1) 확장 사용 연습 

- 프로젝트 생성시 다음의 라이브러리를 추가하시오
  - web
  - spring data jpa
  - postgreSQL driver
  - docker compose support
- docker 확장 패널에서 컨테이너를 실행하시오
- docker 컨테이너에서 log를 조회하시오.


## compose.yml 예시

```yaml
services:
  postgres:
    image: 'postgres:18.1-alpine'
    environment:
      - 'POSTGRES_DB=mydatabase'
      - 'POSTGRES_PASSWORD=secret'
      - 'POSTGRES_USER=myuser'
    ports:
      - '5432:5432'
```