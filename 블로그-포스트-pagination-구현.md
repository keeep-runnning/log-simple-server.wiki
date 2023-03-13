## pagination

서버에 있는 데이터를 클라이언트에 한 번에 제공할 수 없으므로, 서버는 페이지 단위로 나누어서 데이터를 제공한다.

구현 방법에 따라서 `Offset pagination`과 `Cursor-based pagination`으로 나눌 수 있다.

## Offset pagination

- 클라이언트에서 `페이지 번호`를 제공하면서 데이터를 요청하면, 서버는 데이터를 정렬 후, 요청받은 번호의 페이지 데이터를 조회해 제공한다.

- SQL의 `limit`, `offset`을 이용해 구현할 수 있다.
  - `offset`은 `페이지 번호`와 `페이지 크기`로 구할 수 있다.
  - `limit`은 `페이지 크기`이다.

- 페이지 번호를 클릭해 페이지를 이동하는 UI와 어울린다.

- 단점
  - 페이지를 요청하는 사이에 데이터의 변화가 있는 경우, 서버에서 중복된 데이터를 가져오거나, 누락되는 데이터가 있을 수 있다.
  - 예시: 페이지 크기를 `3`으로 가정
    1. 처음에 `id`를 기준으로 오름차순 정렬된 `6`개의 데이터가 있다.
        | id |
        | -- |
        |  1 |
        |  3 |
        |  5 |
        |  6 |
        | 11 |
        | 25 |
    2. 클라이언트에서 첫 번째 페이지를 조회한다. (offset `0`, limit `3`)
       - `1`, `3`, `5`를 조회한다.
    3. `id`가 `3`, `5`에 해당하는 데이터가 삭제되었다.
        | id |
        | -- |
        |  1 |
        |  6 |
        | 11 |
        | 25 |
    4. 클라이언트가 두 번째 페이지를 조회한다. (offset `3`, limit `3`)
       - `25`만 조회된다.
       - `6`, `11`은 조회한 적이 없는데도 누락된다.

## Cursor-based pagination

- 서버가 페이지 조회 후 응답할 때, 다음 페이지 조회를 위한 cursor를 포함해서 응답한다.
  - cursor는 현재 페이지의 가장 마지막 데이터의 식별자이다. (식별자를 기준으로 정렬했다고 가정했을 때)
  - 정렬 기준에 따라 cursor에 포함될 내용이 변경될 수 있다.

- 클라이언트가 다음 페이지를 요청할 때, 직전에 받은 cursor를 함께 전달한다.
  - 처음 요청할 때는 cursor가 없을 수 있고, 서버는 이런 경우 첫 페이지를 제공한다.

- 서버는 데이터를 정렬 후, **cursor 값에 해당하는 데이터의 다음 데이터**부터 한 페이지를 조회해 응답한다.

- cursor는 직전 요청에서 어떤 데이터까지 조회했는지 기록하는 역할을 한다.

## 구현: Cursor-based pagination으로 구현

클라이언트에서 블로그 포스트 리스트를 `infinite scroll`로 구현하고 싶었기 때문에, 서버에서는 `infinite scroll`과 어울리는 `Cursor-based pagination`으로 구현했다.

### Prisma를 이용한 구현

Prisma가 제공하는 `findMany` 메서드를 이용해 구현했다.

- id를 기준으로 내림차순 정렬했다.
  - 포스트 작성 시간을 기준으로 내림차순 정렬해도 된다.
  - id column을 자동 증가하도록 설정했기 때문에 id를 기준으로 내림차순 정렬하면, 자연스럽게 작성 시간 기준으로도 내림차순 정렬이 된다.

- cursor가 없다면 첫 페이지를 제공한다.

- cursor가 있다면, **cursor가 가리키는 row의 다음 row**부터 한 페이지를 제공한다.

```js
export async function findPageByAuthorName({ authorName, cursor, pageSize }) {
  // findMany에 argument로 전달할 filter 객체
  const filter = {
    take: pageSize,
    where: {
      author: {
        username: authorName,
      },
    },
    orderBy: {
      // id를 기준으로 내림차순 정렬.
      id: "desc",
    },
    include: {
      author: {
        select: {
          username: true,
        },
      },
    },
  };

  if (cursor) {
    // cursor가 있다면, id가 cursor 미만인 row를 조회한다.
    filter.where.id = {
      lt: cursor,
    };
  }

  return await db.post.findMany(filter);
}
```
