## Prisma CLI, Prisma Client

### Prisma CLI

- `prisma migrate dev`, `prisma db push` , `prisma generate` 같은 명령어를 통해 prisma 프로젝트를 다룰 수 있게 해준다.
- dev dependency로 설치

### Prisma Client

- 데이터베이스에 query를 한다.
- prisma schema에 맞게 prisma client를 생성해, 코드 작성할 때 에디터에서 자동완성을 지원한다.
- 사용하기 전에 `prisma generate` 명령어를 수행해, prisma schema에 맞는 prisma client를 생성해주어야 한다.
  - prisma schema 파일을 변경했다면 이를 반영한 prisma client를 생성하기 위해 `prisma generate` 명령어를 수행해주어야 한다.
  - prisma client 패키지를 처음 설치할 때, 암묵적으로 `prisma generate`를 실행해준다.
  - dev 모드로 migrate 할 때(`prisma migrate dev` 실행 시), 암묵적으로 `prisma generate`를 실행해준다.

## Prisma를 사용할 때 Workflow

1. prisma schema 파일을 변경한다. (model을 정의, 변경 등)
2. `prisma migrate` 혹은 `prisma db push` 명령어를 통해 DB와 동기화한다.

### 개발환경

- prisma schema를 변경하고, `prisma migrate dev` 명령어나 `prisma db push` 명령어를 통해 개발용 DB와 동기화한다.
- migration history를 기록하고, 배포환경에도 반영할 예정이라면 `prisma migrate dev`를 이용한다.
- 단순히 개발용 DB와 동기화해 빠르게 테스트를 하고 싶다면, `prisma db push`를 이용한다.

### 배포환경

- `prisma migrate deploy` 명령어를 통해, 개발하면서 쌓아온 migration history와 배포용 DB를 동기화한다.
- 만약, 개발하면서 migration history를 기록하지 않았다면, `prisma db push`를 통해 배포당시의 prisma schema와 배포용 DB를 동기화할 수도 있다.
