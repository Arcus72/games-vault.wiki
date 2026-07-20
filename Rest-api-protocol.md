## POST /api/games

Downloads list of games (id, title, price, is on wishlist).

### Request

- **Query Parameters:**

  | Parameter                | Type                                                                       | Description                        |
  | :----------------------- | :------------------------------------------------------------------------- | :--------------------------------- |
  | `page`                   | Integer \| None                                                            | Page number                        |
  | `filters.name`           | String \| None                                                             | Game name / part of name           |
  | `filters.maxPrice`       | ("Free","under 5$","under 10$","under 20$","under 50$","No limit") \| None | Upper limit of games prices.       |
  | `filters.yearSpan.start` | Integer \| None                                                            | Lower bound of games release year. |
  | `filters.yearSpan.end`   | Integer \| None                                                            | Upper bound of games release year. |
  | `filters.languages`      | String list \| None                                                        | List of languages                  |
  | `filters.tags`           | String list \| None                                                        | List of tags                       |

- **Response Fields:** (200 OK)

  | Field                    | Type          | Description                                                          |
  | :----------------------- | :------------ | :------------------------------------------------------------------- |
  | `success`                | True          | Indicates whether the request succeeded. Value is `True` on success. |
  | `games`                  | Array\<Game\> | List of games                                                        |
  | `games[].id`             | String        | Unique game identifier                                               |
  | `games[].title`          | String        | Game title                                                           |
  | `games[].price`          | Decimal       | Game price                                                           |
  | `games[].currency`       | String        | Price currency                                                       |
  | `games[].isWishList`     | Boolean       | Whether the game is on the wishlist                                  |
  | `games[].imgUrl`         | String        | Game image URL                                                       |
  | `games[].steamUrl`       | String        | Game's Steam page URL                                                |
  | `pagination.currentPage` | Integer       | Current page number                                                  |
  | `pagination.totalPages`  | Integer       | Total number of pages                                                |

## POST /api/library

Downloads list of games from users library (id, title, price, is on wishlist).

### Request

- **Query Parameters:**

  | Parameter                | Type                                                                       | Description                        |
  | :----------------------- | :------------------------------------------------------------------------- | :--------------------------------- |
  | `type`                   | "all" \| "hidden" \| "wishlist"                                            | status of the game in library      |
  | `page`                   | Integer \| None                                                            | Page number                        |
  | `filters.name`           | String \| None                                                             | Game name / part of name           |
  | `filters.maxPrice`       | ("Free","under 5$","under 10$","under 20$","under 50$","No limit") \| None | Upper limit of games prices.       |
  | `filters.yearSpan.start` | Integer \| None                                                            | Lower bound of games release year. |
  | `filters.yearSpan.end`   | Integer \| None                                                            | Upper bound of games release year. |
  | `filters.languages`      | String list \| None                                                        | List of languages                  |
  | `filters.tags`           | String list \| None                                                        | List of tags                       |

- **Response Fields:** (200 OK)

  | Field                    | Type          | Description                                                          |
  | :----------------------- | :------------ | :------------------------------------------------------------------- |
  | `success`                | True          | Indicates whether the request succeeded. Value is `True` on success. |
  | `games`                  | Array\<Game\> | List of games                                                        |
  | `games[].id`             | String        | Unique game identifier                                               |
  | `games[].title`          | String        | Game title                                                           |
  | `games[].price`          | Decimal       | Game price                                                           |
  | `games[].currency`       | String        | Price currency                                                       |
  | `games[].isWishList`     | Boolean       | Whether the game is on the wishlist                                  |
  | `games[].imgUrl`         | String        | Game image URL                                                       |
  | `games[].steamUrl`       | String        | Game's Steam page URL                                                |
  | `pagination.currentPage` | Integer       | Current page number                                                  |
  | `pagination.totalPages`  | Integer       | Total number of pages                                                |

## POST /api/message

Sends a question to the chatbot.

- **Query Parameters:**

  | Parameter                | Type                                                                       | Description                        |
  | :----------------------- | :------------------------------------------------------------------------- | :--------------------------------- |
  | `question`               | String                                                                     | User's question to the chatbot     |
  | `filters.maxPrice`       | ("Free","under 5$","under 10$","under 20$","under 50$","No limit") \| None | Upper limit of games prices.       |
  | `filters.yearSpan.start` | Integer \| None                                                            | Lower bound of games release year. |
  | `filters.yearSpan.end`   | Integer \| None                                                            | Upper bound of games release year. |
  | `filters.languages`      | String list \| None                                                        | List of languages                  |
  | `filters.tags`           | String list \| None                                                        | List of tags                       |

- **Response Fields:** (200 OK)

  | Field                | Type          | Description                                                       |
  | :------------------- | :------------ | :---------------------------------------------------------------- |
  | `success`            | True          | Whether the request succeeded. Value is `True` in case of success |
  | `response`           | String        | Chatbot's response                                                |
  | `games`              | Array\<Game\> | List of recommended games                                         |
  | `games[].id`         | String        | Unique game identifier                                            |
  | `games[].title`      | String        | Game title                                                        |
  | `games[].price`      | Decimal       | Game price                                                        |
  | `games[].currency`   | String        | Price currency                                                    |
  | `games[].isWishList` | Boolean       | Whether the game is on the wishlist                               |
  | `games[].imgUrl`     | String        | Game image URL                                                    |
  | `games[].steamUrl`   | String        | Game's Steam page URL                                             |

## Error Responses

- **Error Fields:**
  | Field | Type | Description |
  | :--- | :--- | :--- |
  | `success` | False | It always returns `False` in case of an error. |
  | `error` | String | Error code (e.g. `INVALID_QUERY_PARAMETER`) |
  | `message` | String | Human-readable error description |

### Error codes

- INVALID_QUERY_PARAMETER - desc
- INVALID_QUERY_PARAMETER - desc
- INVALID_QUERY_PARAMETER - desc
- INVALID_QUERY_PARAMETER - desc
- INVALID_QUERY_PARAMETER - desc
- INVALID_QUERY_PARAMETER - desc
