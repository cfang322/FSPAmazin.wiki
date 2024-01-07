# Database for Amazin' 

## Table: users

| Column Name    | Data Type | Details                                  |
|-----------------|-----------|---------------------------------------|
| id              | bigint    | not null, primary key                     |
| username       | string    | not null, indexed, unique                 |
| email          | string    | not null, indexed, unique                 |
| password_digest| string    | not null                                 |
| session_token  | string    | not null, indexed, unique                |
| created_at     | datetime  | not null                                 |
| updated_at     | datetime  | not null                                 |

- Index on `username`, unique: true
- Index on `email`, unique: true
- Index on `session_token`, unique: true


## Table: products

| Column Name | Data Type | Details                           |
|-------------|-----------|-----------------------------------|
| id          | bigint    | not null, primary key              |
| name        | string    | not null                           |
| description | text      | not null                           |
| price       | integer   | not null                           |
| created_at  | datetime  | not null                           |
| updated_at  | datetime  | not null                           |

## Table: carts

| Column Name | Data Type | Details                           |
|-------------|-----------|-----------------------------------|
| id          | bigint    | not null, primary key              |
| user_id     | bigint    | not null, indexed, foreign key     |
| created_at  | datetime  | not null                           |
| updated_at  | datetime  | not null                           |

- Index on `user_id`
- `belongs_to :user`

---

## Table: cart_items

| Column Name | Data Type | Details                           |
|-------------|-----------|-----------------------------------|
| id          | bigint    | not null, primary key              |
| cart_id     | bigint    | not null, indexed, foreign key     |
| product_id  | bigint    | not null, indexed, foreign key     |
| quantity    | integer   | not null                           |
| created_at  | datetime  | not null                           |
| updated_at  | datetime  | not null                           |

- Index on `cart_id`
- Index on `product_id`
- `belongs_to :cart`
- `belongs_to :product`

### Reviews

| Column Name   | Data Type   | Details                      |
|---------------|-------------|------------------------------|
| id            | bigint      | not null, primary key         |
| user_id       | bigint      | not null, foreign key         |
| product_id    | bigint      | not null, foreign key         |
| rating        | integer     | not null                     |
| comment       | text        |                              |
| created_at    | datetime    | not null                     |
| updated_at    | datetime    | not null                     |

**Associations:**
- `belongs_to :user`
- `belongs_to :product`
