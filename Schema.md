## User Schema
```javascript 
const UserSchema = new Schema({
  name: {
    type: String,
    required: true
  },
  email: {
    type: String,
    required: true,
    unique: true
  },
  password: {
    type: String,
    required: true
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
})
```
## Food Schema
``` javascript
const foodSchema = new Schema({
  user: {
    type: Schema.Types.ObjectId,
    ref: 'users'
  },
  name: {
    type: String,
    required: true
  },
  expirationDate: {
    type: Date,
    required: false
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
});
```
## User Recipes
```javascript
const recipeSchema = new Schema({
  user: {
    type: Schema.Types.ObjectId,
    ref: 'users'
  },
  name: {
    type: String,
    required: true
  },
  recipeUrl: {
    type: String,
    required: true
  },
  imgUrl: {
    type: String,
    required: false
  },
  createdAt: {
    type: Date,
    default: Date.now
  }
});
```

## Users
| **column name**   | **data type** | **details**      |
|-------------------|---------------|------------------|
| `id`              | integer       | primary key      |
| `user name`       | string        | not null         |
| `email`           | string        | not null, unique |
| `password_digest` | string        | not null, unique |
| `session_token`   | string        | not null, unique |

## Food Table
| **column name**   | **data type** | **details** |
|-------------------|---------------|-------------|
| `id`              | integer       | primary key |
| `user_id`         | integer       | not null    |
| `name`            | string        | not null    |
| `expiration date` | integer       | optional    |

## User Recipes
| **column name** | **data type** | **details** |
|-----------------|---------------|-------------|
| `id`            | integer       | primary key |
| `title`         | string        | not null    |
| `imgUrl`        | string        | optional    |
| `linkUrl`       | string        | not null    |
