## GET /api/games

Downloads list of games (id, title, price, is on wishlist).

### Request

- **Query Parameters:**
  | Parametr | Typ | Opis |
  | :--- | :--- | :--- |
  | `page` | Integer \ null | Page number |
  | `limit` | Integer \ null | Amout of games per page |
  | `name` | String \ null | game name / part of name |
  | `maxPrice` | Decimal \ null | Upper limit of games prices |
  | `languages` | String list | list of languages|
  | `categories` | String list | list of categories |
  | `genres` | String list | List of genres |

- Response (200 OK)

```json
{
  "success": true,
  "games": [
    {
      "id": "g-9842",
      "title": "The Witcher 3: Wild Hunt",
      "price": 129.99,
      "currency": "PLN",
      "isWishList": false,
      "imgUrl": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1465360/header.jpg?t=1782403733",
      "steamUrl": "https://store.steampowered.com/app/1465360/SnowRunner/"
    },
    {
      "id": "g-1105",
      "title": "Cyberpunk 2077",
      "price": 199.9,
      "currency": "PLN",
      "isWishList": false,
      "imgUrl": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1465360/header.jpg?t=1782403733",
      "steamUrl": "https://store.steampowered.com/app/1465360/SnowRunner/"
    },
    {
      "id": "g-3341",
      "title": "Hades II",
      "price": 138.5,
      "currency": "PLN",
      "isWishList": false,
      "imgUrl": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1465360/header.jpg?t=1782403733",
      "steamUrl": "https://store.steampowered.com/app/1465360/SnowRunner/"
    }
  ],
  "pagination": {
    "currentPage": 1,
    "totalPages": 4
  }
}
```

### Error Responses (Błędy)

```json
{
  "success": false,
  "error": "INVALID_QUERY_PARAMETER",
  "message": "The parameter 'maxPrice' must be a valid decimal number."
}
```

## POST /api/message

Sends a question to chatbot

- **Query Parameters:**
  | Parametr | Typ | Opis |
  | :--- | :--- | :--- |
  | `question` | String | user's question to chatbot |
  | `name` | String \ null | game name / part of name |
  | `maxPrice` | Decimal \ null | Upper limit of games prices |
  | `languages` | String list | list of languages|
  | `categories` | String list | list of categories |
  | `genres` | String list | List of genres |
  - Response (Odpowiedź - 200 OK)

```json
{
  "success": true,
  "response": "This is the list of games that will suit you best:",
  "games": [
    {
      "id": "g-9842",
      "title": "The Witcher 3: Wild Hunt",
      "price": 129.99,
      "currency": "PLN",
      "isWishList": false,
      "imgUrl": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1465360/header.jpg?t=1782403733",
      "steamUrl": "https://store.steampowered.com/app/1465360/SnowRunner/"
    },
    {
      "id": "g-1105",
      "title": "Cyberpunk 2077",
      "price": 199.9,
      "currency": "PLN",
      "isWishList": true,
      "imgUrl": "https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/1465360/header.jpg?t=1782403733",
      "steamUrl": "https://store.steampowered.com/app/1465360/SnowRunner/"
    }
  ]
}
```

### Error Responses (Błędy)

```
{
  "success": false,
  "error": "INVALID_QUERY_PARAMETER",
  "message": "The parameter 'maxPrice' must be a valid decimal number."
}
```
