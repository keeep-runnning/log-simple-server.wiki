## 기존 코드에서 불편했던 점

요청을 처리하는 미들웨어 하나가

- `query string`, `request body`에서 필요한 값을 얻기
- `DB` 사용하기
- 비즈니스 로직 처리하기
- 응답 생성하기

등 다양한 역할을 한다.

하나의 미들웨어가 비대해져서 코드를 읽기 힘들다.

## Layer를 나누어 개선하기

- `Spring MVC` 같은 다른 프레임워크에서는 `controller` - `service` - `repository` 형태로 `layer`를 나누어 코드를 작성한다.
- `log-simple-server`는 복잡하지 않으므로 `controller` - `repository` 형태로 `layer`를 나누기로 했다.
  - 비즈니스 로직이 많지 않으므로(대부분 `DB`를 통한 입출력이므로) `service` `layer`를 별도로 만들지 않았다.
- 개선된 구조
  - `router` - `validator` - `controller` - `repository`
    - `router`: 경로에 따라 라우팅
    - `validator`: `query string`, `request body` 등을 검증
    - `controller`: `repository`를 사용해 데이터 처리, 비즈니스 로직 처리, 응답 생성
    - `repository`: `DB`에 접근
