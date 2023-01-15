## express-validator 라이브러리 사용할 때 알고 있으면 좋은 점

- validator.js 라이브러리를 감싸서 만든 express 미들웨어이다.
- validator.js는 기본적으로 string 타입의 입력만 검증하기 때문에, express-validator도 검증을 위해 먼저 입력을 string 타입으로 변환해서 검증한다고 한다.

## 예시

### 입력이 문자열, 필수값이어야 하는 경우

예시: 블로그 포스트 제목

```js
export const titleBodyValidator = body("title")
  .isString()
  .withMessage("블로그 포스트 제목이 유효하지 않습니다")
  .bail()
  .trim()
  .notEmpty()
  .withMessage("블로그 포스트 제목을 입력해주세요")
  .bail()
  .isLength({ max: 100 })
  .withMessage("블로그 포스트 제목은 최대 100자까지 입력할 수 있습니다");
```

- `isString`으로 문자열인지 체크
- `trim` 후, `notEmpty`로 문자열의 길이가 1 이상인지 체크
- `bail`은 유효하지 않은 경우, 더 이상 검증을 하지 않겠다는 의미

### 입력이 문자열, 빈 문자열 허용, 해당 필드가 반드시 존재해야 하는 경우

예시: 유저 소개

```js
export const introductionBodyValidator = body("introduction")
  .isString()
  .withMessage("소개가 유효하지 않습니다")
  .trim();
```

- req.body.introduction이 undefined, null이면 안된다. 존재해야 한다.
  - `isString`으로 문자열인지 검증하면 된다.
  - undefined이거나 null이면 string 타입이 아니라서 통과하지 못한다.
  - 즉 `isString`으로 검증이 가능한 부분이다.
- `isString`으로 문자열인지 검증하고, `trim` 처리만 해준다.

### optional 값이지만, 존재할 경우 number 타입이어야 하는 경우

예시: 페이지네이션의 커서

```js
export const cursorQueryValidator = query("cursor")
  .optional()
  .isInt()
  .withMessage("커서가 유효하지 않습니다")
  .toInt();
```

- `optional`로 req.query.cursor는 optional한 값임을 선언한다.
  - req.query.cursor는 undefined이면, 검증하지 않는다.
- 값이 존재하는 경우, `isInt`로 정수 형태의 문자열인지 체크한다. (query string이므로 기본적으로 string 타입)
- 검증을 통과했다면, `toInt`로 number 타입으로 변환한다.
