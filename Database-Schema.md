#Database Schema

## `Users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| first_name      | varchar   | not null              |
| last_name       | varchar   | not null              |
| email           | varchar   | not null, unique      |
| hashed_password | varchar   | not null              |
| created_at      | datetime  | not null              |
| updated_at      | datetime  | not null              |

## `Portfolios`
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| user_id          | integer   | not null              |
| cash_balance     | integer   | not null              |
| total_investment | integer   | not null              |
| portfolio_stats  | array     | not null              |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |

## `Transactions`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| user_id      | integer   | not null              |
| stock_id     | integer   | not null              |
| order_price  | integer   | not null              |
| order_volume | integer   | not null              |
| order_type   | integer   | not null              |
| created_at   | datetime  | not null              |
| updated_at   | datetime  | not null              |

## `Watchlists` 
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | varchar   | not null              |
| user_id     | integer   | not null              |

## `Lists`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| stock_id     | integer   | not null              |
| watchlist_id | integer   | not null              |

## `Stocks`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| name         | varchar   | not null              |
| ticker       | varchar   | not null              |
| market_price | integer   | not null              |

## `Tags`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| stock_id     | integer   | not null              |
| tag_name     | varchar   | not null              |

