## 에러처리 미들웨어

- 미들웨어 체인에서 에러가 발생한 경우, 에러를 받아서 처리할 수 있는 미들웨어
- 다른 미들웨어와 다르게, `error`, `req`, `res`, `next` 4개의 매개변수를 가지는 함수

```js
const app = express();

/* 
 1. 미들웨어에서 에러가 발생
  -> 에러 처리 미들웨어가 처리
*/
app.get("/errors/throw", (req, res, next) => {
  throw new Error("error from /errors/throw");
});

/* 
 2. 미들웨어에서 발생한 에러를 catch 해, 인자로 넘기면서 명시적으로 next를 호출
  -> 에러 처리 미들웨어가 처리
*/
app.get("/errors/next", (req, res, next) => {
  next(new Error("error from /errors/next"));
});

// 에러처리 미들웨어
app.use((error, req, res, next) => {
  console.error("error middleware:", error);
  res.sendStatus(500);
});
```

- 미들웨어에서 에러가 발생했고, 처리되지 않으면 에러 처리 미들웨어로 실행 흐름이 이동
- 미들웨어에서 발생한 에러를 catch 해, 인자로 넘기면서 명시적으로 `next`를 호출하면 에러처리 미들웨어로 실행 흐름이 이동
  - `next` 함수는 다음 미들웨어로 이동하는 기능도 있지만, 에러를 인자로 넘기면서 호출하면 express에 명시적으로 에러를 전달한다. express는 받은 에러를 에러 처리 미들웨어를 통해 처리한다.

## async 미들웨어에서 에러가 발생한 경우

- async 미들웨어에서 에러가 발생하면 에러 처리 미들웨어가 에러를 처리하지 못한다.
  - express 버전 `5` 부터는 async 미들웨어에서 발생한 에러도 에러 처리 미들웨어가 처리할 수 있다고 한다.
  - async 함수에서 에러가 발생하면, 발생한 에러를 reject 하는 promise를 반환한다.
    - 에러를 처리하고 싶다면 catch 핸들러에서 에러를 처리할 수 있다.
  - **발생한 에러가 에러 처리 미들웨어에 전달되지 않는다.**
  
```js
const app = express();

/* 
 1. async 미들웨어에서 에러가 발생한 경우 
  => 에러처리 미들웨어가 처리하지 못함
*/
app.get("/async-errors/throw", async (req, res, next) => {
  throw new Error("async-error from /async-errors/throw");
});

/*
 2. async 미들웨어에서 발생한 에러를 catch 해 인자로 넘기면서 next를 호출
  => next를 명시적으로 호출해 에러를 express 에게 전달했으므로, 에러처리 미들웨어가 에러 처리
*/
app.get("/async-errors/next", async (req, res, next) => {
  next(new Error("async-error from /async-errors/next"))
});

app.use((error, req, res, next) => {
  console.error("error middleware:", error);
  res.sendStatus(500);
});
```

- 즉, <u>async 미들웨어를 사용할 때, 에러 처리 미들웨어에서 에러를 처리하도록 하고 싶다면,</u> 에러를 그냥 두면 안된다. 에러를 catch 한 다음에 <u>next를 명시적으로 호출</u>해주어야 한다.

## express-async-errors

express-async-errors 를 사용하면, async 미들웨어에서 발생한 에러를 에러처리 미들웨어에서 처리할 수 있게 해준다.

```js
import express from "express";
// express-async-errors 사용
import "express-async-errors"

const app = express();

// async 미들웨어에서 에러가 발생한 경우
// express-async-errors를 사용했기 때문에, 에러 처리 미들웨어에서 에러를 처리할 수 있다.
// 굳이 에러를 인자로 넘기면서 명시적으로 next를 호출할 필요도 없다.
app.get("/async-errors/throw", async (req, res, next) => {
  throw new Error("async-error from /async-errors/throw");
});

app.use((error, req, res, next) => {
  console.error("error middleware:", error);
  res.sendStatus(500);
});
```

## log-simple-server에 적용

### 기존코드

```js
export async function createPost(req, res, next) {
  const { title, content } = req.body;
  const { id: authorId } = req.user;
  try {
    const newPost = await postsRepository.create({ title, content, authorId });
    return res.status(201).json({
      id: String(newPost.id),
      title: newPost.title,
      content: newPost.content,
      author: newPost.User.username,
      createdAt: newPost.createdAt.toISOString(),
    });
  } catch (error) {
    console.error(error);
    next(error);
  }
}

export async function getPostById(req, res, next) {
  const { postId } = req.params;
  try {
    const post = await postsRepository.findById(postId);
    if (!post) {
      const postNotFoundError = new BusinessError({
        errorCode: "post-001",
        message: "블로그 포스트가 없습니다.",
        statusCode: 404,
      });
      return next(postNotFoundError);
    }
    return res.json({
      id: String(post.id),
      title: post.title,
      content: post.content,
      author: post.User.username,
      createdAt: post.createdAt.toISOString(),
    });
  } catch (error) {
    console.error(error);
    next(error);
  }
}
```

- 에러가 발생할 가능성이 있는 코드를 try-catch로 감싸고, next를 이용해 명시적으로 express에게 에러를 전달한다.
- 대부분의 controller(미들웨어) 코드에서 repository를 의존하고 있기 때문에, <u>try-catch로 감싸고 명시적으로 next를 호출하는 코드가 여러 곳에서 반복된다.</u>

### express-async-errors를 사용하므로써 개선된 코드

```js
export async function createPost(req, res) {
  const { title, content } = req.body;
  const { id: authorId } = req.user;
  const newPost = await postsRepository.create({ title, content, authorId });
  res.status(201).json({
    id: String(newPost.id),
    title: newPost.title,
    content: newPost.content,
    author: newPost.User.username,
    createdAt: newPost.createdAt.toISOString(),
  });
}

export async function getPostById(req, res) {
  const { postId } = req.params;
  const post = await postsRepository.findById(postId);
  if (!post) {
    throw new BusinessError({
      errorCode: "post-001",
      message: "블로그 포스트가 없습니다.",
      statusCode: 404,
    });
  }
  res.json({
    id: String(post.id),
    title: post.title,
    content: post.content,
    author: post.User.username,
    createdAt: post.createdAt.toISOString(),
  });
}
```

- async 미들웨어에서 발생한 에러를 에러처리 미들웨어에서 처리할 수 있다.
- controller(미들웨어) 코드에서 반복되던 try-catch와 next 호출이 사라졌다.
  - 에러처리 미들웨어가 에러를 처리하도록 하기 위해, error를 catch 해서 명시적으로 next를 호출할 필요가 없어졌다.
- 코드가 간결해졌다.
