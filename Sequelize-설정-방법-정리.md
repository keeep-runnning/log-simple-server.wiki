## Sequelize?

ORM 중 하나이다.

- 객체와 관계형 데이터베이스의 데이터를 매핑해준다.
- 객체와 관계형 데이터베이스 간의 차이를 해결해준다.
- 직접 sql을 사용할 필요 없이 js를 통해 데이터베이스를 다룰 수 있다.
- 물론, 데이터베이스를 다루기 때문에 별도의 DB 드라이버는 필요하다.

## Sequelize 설정하기

- MySQL을 사용한다고 가정.

### DB 관련 설정 파일 작성

- config/config.js

  ```js
  require("dotenv").config();  

  module.exports = {
    "development": {
        "username": process.env.DB_USERNAME,
        "password": process.env.DB_PASSWORD,
        "database": process.env.DB_DATABASE,
        "host": "127.0.0.1",
        "dialect": "mysql"
    },
  };
  ```

  - 사용할 데이터베이스에 대한 설정을 설정 파일에 작성한다.
    - 유저 이름, 비밀번호, 데이터베이스 이름 등을 설정한다.
  - 환경(`"development"`, `"production"` 등)에 따라 다른 설정을 할 수 있다.
  - 민감한 정보는 환경변수로 관리할 수 있다.

### Sequelize 설정 - DB 연결 및 모델 정의

#### DB 연결

- 데이터베이스와 연결하기 위해, 설정 정보를 넘기면서 Sequelize 인스턴스를 생성한다.

  ```js
    const Sequelize = require("sequelize");
    const env = process.env.NODE_ENV || "development";
    const config = require("../config/config")[env];

    const sequelize = new Sequelize(config.database, config.username, config.password, config);
  ```

#### 모델 정의

##### 모델

- Sequelize에서 중요한 개념이다.
- 테이블을 추상화 한 것이 모델이다.
- Model 클래스를 확장한(상속한) 클래스이다.
- 테이블 이름, 테이블이 가진 column에 대한 정보 등을 담고 있다.
- 데이터베이스 안의 테이블 이름과 Sequelize의 모델이름이 동일할 필요는 없다.
  - 주로, 데이터베이스 이름은 "users"와 같이 복수형으로, 모델이름은 "User"와 같이 단수형으로 나타낸다.

##### 모델 정의하기

  1. Sequelize가 제공하는 Model class를 extends 한 모델 클래스(예를 들면 유저를 표현하기 위한 User class)를 정의한다.
  2. 모델 클래스의 init static 메서드를 db와 테이블 관련 설정을 넘기면서 호출한다.

- 예시
  - models/user.js
    - 별도의 파일로, User 모델 설정을 분리했다.
    - sequelize 전체 설정을 하는 파일인 index.js에서 export 된 User class를 import 해서 static init 메서드만 호출하면 된다.
    - 그 이후부터는 User class 자체가 Model이 되며, User class가 제공하는 다양한 메서드를 이용해 db를 조작할 수 있다.

    ```js
    const { Model, DataTypes } = require("sequelize");

    module.exports = class User extends Model {
      // static init 메서드 정의
      static init(sequelize) {
        // 내부적으로 부모 class의 init 메서드를 호출해 모델의 정의한다.
        return super.init({
          // Model attribute, 즉 테이블 column을 정의한다.
          username: {
            type: DataTypes.STRING(20),
            allowNull: false,
            unique: true
          },
          email: {
            type: DataTypes.STRING,
            allowNull: false,
            unique: true
          },
          password: {
            type: DataTypes.STRING,
            allowNull: false
          },
          shortIntroduction: {
            type: DataTypes.STRING,
            allowNull: true
          },
          introduction: {
            type: DataTypes.TEXT,
            allowNull: true
          }
        }, {
          // 테이블 옵션을 정의한다.
          sequelize, // db connection을 넘겨야 한다고 함.
          timestamps: true, // createdAt, updatedAt 컬럼이 자동으로 추가된다.
          underscored: true, // 컬럼이름이 snake case로 생성된다.
          modelName: "User",
          tableName: "users",
          charset: "utf8mb4",
          collate: "utf8mb4_general_ci"
        });
      }
    };
    ```

  - models/index.js
    - Sequelize 전체 설정 파일

    ```js
    const User = require("./user");

    // Model을 상속한 User의 init을 호출해,
    // 결과적으로는 Model.init을 호출해 사용할 User 모델을 정의한다.
    User.init(sequelize);

    // 이후로 User class가 제공하는 메서드를 이용해 db를 조작할 수 있다.
    ```

##### 모델간의 연관관계 설정하기

- 관계형 데이터베이스의 테이블 간에는 관계가 있다.
  - 테이블 간의 관계는 FK(Foreign key) 와 PK(Primary key)로 정의된다.
  - 참조하는 테이블의 FK가 참조되는 테이블의 PK를 참조한다.
- 관계형 데이터베이스의 관계에는 `1:1`, `1:N`, `N:M` 관계가 있다.
- 테이블을 추상화한 Sequelize 의 모델에도 이를 설정해야 한다.

- 예시
  - User 모델(users 테이블)과 Post 모델(posts 테이블): 1:N 연관관계
    - 유저 한 명은 여러 개의 포스트를 작성할 수 있다.
    - 포스트 하나는 한 명의 작성자가 작성한다.
    - User 모델은 hasMany 메서드로 Post와 연관관계를 정의한다.
    - Post 모델은 belongsTo 메서드로 User와 연관관계를 정의한다.
    - 내부적으로 posts 테이블이 FK를 가지고, users 테이블의 PK를 참조하는 형식으로 설정된다.
      - 1:N에서 FK는 N 쪽에 위치한다.(1쪽에 위치하면, 표 형태의 테이블 구조상 1쪽의 PK가 중복될 수 밖에 없다.)

### 전체적인 설정 정리

- config/config.js
  - `연결할 데이터베이스 관련 설정`을 관리한다.

  ```js
  require("dotenv").config();

  module.exports = {
    // 환경 별로 데이터베이스 유저 이름/비밀번호 및 데이터베이스 이름 등을 설정한다.
    "development": {
      "username": process.env.DB_USERNAME,
      "password": process.env.DB_PASSWORD,
      "database": process.env.DB_DATABASE,
      "host": "127.0.0.1",
      "dialect": "mysql"
    },
    ...
  };
  ```

- models/index.js
  - `Sequelize 설정`을 한다.

  ```js
  const Sequelize = require("sequelize");

  const env = process.env.NODE_ENV || "development";
  const config = require("../config/config")[env];
  const User = require("./user");
  const Post = require("./post");

  const db = {};

  // Sequelize 인스턴스를 생성함으로써, DB와 연결한다.
  const sequelize = new Sequelize(config.database, config.username, config.password, config);

  // Sequelize에서 사용할 모델을 정의한다.
  // init 메소드를 호출하면, User, Post 모델을 이용해 데이터베이스를 조작할 수 있다.
  User.init(sequelize);
  Post.init(sequelize);

  db.User=User;
  db.Post=Post;

  // 필요한 모델들을 생성한 이후, 연관관계를 설정한다.
  // User 모델과 다른 모델간의 연관관계를 설정한다.
  User.associate(db);
  // Post 모델과 다른 모델간의 연관관계를 설정한다.
  Post.associate(db);

  db.sequelize = sequelize;

  // 모델과 sequelize 인스턴스를 사용할 수 있도록, db 객체를 export 한다.
  module.exports = db;
  ```

- models/user.js
  - `모델 정의`를 하는 static init 메서드를 정의했다.
  - 모델의 `연관관계를 설정`하는 static associate 메서드를 정의했다.

  ```js
  const { Model, DataTypes } = require("sequelize");

  module.exports = class User extends Model {
    static init(sequelize) {
      // Model.init()을 호출해 모델을 정의.
      return super.init({
        username: {
          type: DataTypes.STRING(20),
          allowNull: false,
          unique: true
        },
        email: {
          type: DataTypes.STRING,
          allowNull: false,
          unique: true
        },
        password: {
          type: DataTypes.STRING,
          allowNull: false
        },
        shortIntroduction: {
          type: DataTypes.STRING,
          allowNull: true
        },
        introduction: {
          type: DataTypes.TEXT,
          allowNull: true
        }
      }, {
        sequelize,
        timestamps: true,
        underscored: true,
        modelName: "User",
        tableName: "users",
        charset: "utf8mb4",
        collate: "utf8mb4_general_ci"
      });
    }

    static associate(db) {
      // 다른 모델과 연관관계를 설정한다.
      // 모든 모델은 db 객체를 통해 접근할 수 있다.
      db.User.hasMany(db.Post);
    }
  };
  ```

### Sequelize (Model) 설정과 실제 데이터베이스 동기화하기

sequelize 객체의 sync 메서드를 이용해 Sequelize의 모델과 실제 데이터베이스를 동기화해야 한다.

- 필요성
  - 모델이 정의되었더라도, 데이터베이스에 대응되는 테이블이 없을 수도 있다.
  - 모델에 변경사항이 생겨, 기존의 테이블 구조와 모델 설정이 다를 수도 있다.

- app.js
  - sequelize의 sync 메서드를 호출해 데이터베이스와 동기화한다.

  ```js
  const { sequelize } = require("./models");

  // force 옵션이 true 이면, 이미 테이블이 존재하는 경우 drop하고 새로 생성한다.
  // false 이면, 이미 테이블이 존재하면 아무것도 하지 않는다.
  sequelize.sync({ force: false })
    .then(() => console.log("database is connected..."))
    .catch((error) => console.error(error));  
  ```
