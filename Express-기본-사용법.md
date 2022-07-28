> Express를 공부한 내용을 정리.

- 참고문헌: Node.js 교과서

## app.js 작성하기

- express에서 사용할 `port 번호`와 `미들웨어` 등을 설정한다.
- 예시

    ```js
    const express = require("express");

    // 익스프레스 모듈을 app 변수에 담는다.
    const app = express();

    // key-value 형태의 데이터를 저장할 수 있다.
    // app.get("port")로 "port" 데이터를 조회할 수 있다.
    // 여기서는 "port" 정보를 저장했다. 
    app.set("port", process.env.PORT || 8080);

    // 미들웨어 등록
    app.use(express.json());

    // port를 지정하면서 서버를 구동시킨다.
    // 서버 시작 후 동작할 callback도 함께 등록한다.
    app.listen(app.get("port"), () => {
      console.log(`server is running on ${app.get("port")}...`);
    });
    ```

## nodemon 사용하기

- 개발할 때, 기본적으로, 파일 내용이 변경되면 서버를 다시 실행해야 한다.
- node 명령어 대신 nodemon을 이용해 서버를 동작시키면 파일 내용이 변경되어도 서버를 직접 다시 실행할 필요가 없다.
  - 파일이 변경되면 nodemon이 알아서 서버를 재시작한다.
- 아래처럼 npm script로 등록해 사용하면 된다.

  ```json
  "scripts": {
    "dev": "nodemon app"
  }
  ```

## 미들웨어

- express가 받은 요청은 `미들웨어`들을 통해 처리된다.
  - 전체적인 흐름은 `요청 -> 미들웨어 -> 라우터 -> (에러 핸들러: 에러 처리 미들웨어) -> 응답`
  - **라우터, 에러 핸들러도 미들웨어**이다.
- `함수`이다.
  - `req`, `res`, `next`를 매개변수로 가지는 함수이다.
    - `req`: Http Request를 추상화한 객체
    - `res`: Http Response를 추상화한 객체
    - `next`: 다음 미들웨어로의 이동을 제어하는 함수
  - `에러 처리 미들웨어`만 예외적으로 `err`, `req`, `res`, `next`를 매개변수로 가지는 함수이다.
- app.use를 이용해 장착할 수 있다.
  - `app.use(미들웨어)`: 모든 요청에서 등록한 미들웨어를 실행한다.
  - `app.use("/api", 미들웨어)`: api로 시작하는 요청에서 등록한 미들웨어를 실행한다.
- **장착한 순서대로 동작한다.**
  - 그러므로 **미들웨어를 장착하는 순서가 중요**하다.
  - 장착한 순서대로 동작하므로, 효율적인 순서로 미들웨어를 등록하는 것이 좋을 수 있다.
    - express.static 미들웨어(정적 파일을 찾아서 제공하는 미들웨어)는 앞쪽에 등록하는 게, 뒤쪽에 등록하는 것보다 낫다.
    - 정적인 파일 요청의 경우, express.static을 앞쪽에 등록해야, 쓸데없는 미들웨어를 사용하는 것을 막을 수 있다.
- **미들웨어 내에서 next가 호출되어야 다음 미들웨어로 이동**한다.(다음 미들웨어가 동작한다.)
  - 만약 next를 호출하지 않으면 흐름이 끊겨서 응답하지 않는다.
  - next에 에러 객체를 인자로 넘기면서 `next(err)` 형태로 호출하면, **남아있는 나머지 미들웨어를 모두 건너뛰고, 에러 처리 미들웨어로 이동**한다.
  
### 개발할 때 자주 사용하는 미들웨어

- `morgan`
  - 요청과 응답 로그를 콘솔에 출력해주는 미들웨어.
  - 개발할 때 유용한 것 같다.
- `dotenv`
  - .env 파일로부터 key-value 형태의 환경변수 데이터를 읽어서, 애플리케이션에서 환경변수를 사용할 수 있게 해주는 미들웨어.
  - 민감한 환경변수 값을 외부 파일로 관리하면서, 애플리케이션 내에서 환경변수를 사용할 수 있게 해준다.
  - .env 파일을 보안에 신경 써 잘 관리해야 한다.
- `static`
  - express 내장 미들웨어
  - 정적파일을 찾아서 응답해주는 미들웨어
    - 직접 파일을 찾아서 읽고 응답하는 라우터를 작성할 필요가 없어진다.
  - 정적파일을 찾아야 하는 위치를 선언할 수 있다.
  - `app.use("/img", express.static(path.join(__dirname, "public")))`
    - `"/img/example.png"` 같은 요청을 등록한 express.static 미들웨어가 처리한다.
    - `public` 폴더에서 `example.png`를 찾아서 응답한다.
  - 요청한 정적파일을 찾았다면 응답하고 끝난다.
    - 다음 미들웨어를 실행하지 않는다.
  - 요청한 정적파일을 못 찾았다면 다음 미들웨어를 실행한다.
- `body-parser`
  - Http Request Message body를 파싱해서 req.body에 담아준다.
    - 라우터에서는 req.body를 사용해 http Request Message body를 조회할 수 있다.
  - Http Request Message body가 json 형태이면 `express.json()` 미들웨어를 등록하면 된다.
  - Http Request Message body가 폼 데이터 형태이면 `express.urlencoded()` 미들웨어를 등록하면 된다.
- `cookie-parser`
  - Http Request Message header의 cookie 헤더를 파싱해서 req.cookies에 담아준다.
    - 라우터에서 쿠키를 조회할 때, 직접 header의 cookie를 조회해 문자열을 파싱할 필요가 없다. 단순히 req.cookies 객체를 사용하면 된다.
  - cookie-parser 미들웨어에 secret key를 설정하면 signed cookie를 사용할 수 있다.
    - signed cookie는 암호화가 아니다.
    - 쿠키가 변조되지 않았음을 검증할 수 있다.
    - req.cookies가 아니라 req.signedCookies를 사용해야 한다.
- `express-session`
  - 세션 관리하는 미들웨어
  - 세션 쿠키를 클라이언트에 보낸다.
  - 라우터에서 req.session을 통해, `세션 쿠키에 있는 세션 키와 관련 있는 세션`(`사용자 별 세션`)에 접근할 수 있게 해주는 미들웨어
  - 메모리 등을 이용해 직접 세션을 구현할 필요가 없다.
  - 세션 데이터를 저장하는 기본 저장소는 메모리이다.
    - production에는 적합하지 않으므로 다른 방법을 찾아야 한다.
    - 개발 시에는 메모리 세션 저장소를 사용해도 된다.
  - cookie-parser 미들웨어에 독립적으로 express-session 미들웨어를 사용할 수 있다.
    - 만약 cookie-parser 미들웨어와 함께 사용하려 한다면, 반드시 세션 쿠키를 위한 secret key를 cookie-parser의 secret key와 동일하게 설정해야 한다고 함.

### 에러 처리 미들웨어

- 일반적인 미들웨어와 다르게 err, req, res, next를 매개변수로 하는 함수이다.

- 다른 미들웨어에서 `next(err)`를 만나면, 다음 미들웨어로 이동하지 않고 바로 에러 처리 미들웨어로 이동한다.

- 에러 처리 미들웨어가 에러를 받아서 최종적으로 처리한다.

- 즉, 에러 처리 미들웨어에 에러가 발생했을 때 수행할 로직을 작성해두면 된다.

- 미들웨어는 등록한 순서대로 실행되기 때문에, 요청을 처리할 미들웨어 체인의 중간에 에러 처리 미들웨어가 등록되어 수행되지 않도록, 주로 제일 마지막에 등록한다.

### NotFound 미들웨어

- 요청을 처리할 수 있는 라우터가 존재하지 않는 경우, NotFound 에러를 생성해 던지는 미들웨어

- 다른 미들웨어와 라우터 다음, 예외 처리 미들웨어 직전에 동작하도록 등록하면 된다.

## 라우터를 별도 파일로 분리하기

- app.js에서, 라우터를 `app.get("/api/users/:username", ...)` 형태로 등록하는 대신, 별도의 파일에 라우터를 설정할 수 있다.

- app.js 가 복잡해지는 것을 방지할 수 있다.

- 예시
  - `routers/users.js`에 users와 연관된 라우터들을 등록한다.

  ```js
  const express = require("express");
  
  // 라우터 객체를 만든다.
  const router = express.Router();
  
  // 라우터 객체에 라우터를 등록한다.
  router.get("/:username", ...);

  // 라우터 객체를 export 한다.
  module.exports = router;
  ```

  - app.js에서, 앞서 export 한 라우터 객체를 미들웨어로 등록하면 된다.

  ```js
  const express = require("express");
  const usersRouter = require("./routers/users");
  
  const app = express();
  
  // usersRouter 를 미들웨어로 등록한다.
  // 즉, 라우터 등록.
  app.use("/api/users", usersRouter);
  ```

## app.js의 전체적인 흐름

```text
1. 요청을 처리하는데 필요한 미들웨어 등록

2. 요청을 처리하는 라우터들을 등록

3. 404 Not Found 처리 미들웨어 등록

4. 에러 처리 미들웨어 등록

5. 서버 구동
```
