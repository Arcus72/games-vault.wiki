# POST /api/games

Pobiera listę gier (id, tytuł, cena, czy jest na liście życzeń).

- **Query Parameters:**

| Parameter                | Type                                                                      | Description |
| :----------------------- | :------------------------------------------------------------------------ | :---------- |
| `page`                   | Integer                                                                   | None        |
| `filters.name`           | String                                                                    | None        |
| `filters.maxPrice`       | (0, 5, 10, 20, 50, None) \| None                                          |
| `filters.yearSpan.start` | Integer                                                                   | None        |
| `filters.yearSpan.end`   | Integer                                                                   | None        |
| `filters.languages`      | String list                                                               | None        |
| `filters.tags`           | String list                                                               | None        |
| `filters.sorting`        | ("accuracy", "releaseDate", "name", "priceAsc", "priceDesc", "rating") \  | None        |

- **Response Fields:** (200 OK)

| Field                    | Type          | Description                                                                   |
| :----------------------- | :------------ | :---------------------------------------------------------------------------- |
| `success`                | True          | Wskazuje, czy żądanie się powiodło. W przypadku powodzenia wartość to `True`. |
| `games`                  | Array\<Game\> | Lista gier                                                                    |
| `games[].id`             | String        | Unikalny identyfikator gry                                                    |
| `games[].title`          | String        | Tytuł gry                                                                     |
| `games[].price`          | Decimal       | Cena gry                                                                      |
| `games[].currency`       | String        | Waluta ceny                                                                   |
| `games[].isWishList`     | Boolean       | Czy gra znajduje się na liście życzeń                                         |
| `games[].isHidden`     | Boolean       | Czy gra jest ukryta                                      |
| `games[].imgUrl`         | String        | URL obrazka gry                                                               |
| `games[].steamUrl`       | String        | URL strony gry na Steam                                                       |
| `pagination.currentPage` | Integer       | Numer bieżącej strony                                                         |
| `pagination.totalPages`  | Integer       | Łączna liczba stron                                                           |

## POST /api/library

Pobiera listę gier z biblioteki użytkownika (id, tytuł, cena, czy jest na liście życzeń).

- **Query Parameters:**

| Parameter                | Type                                                                      | Description |
| :----------------------- | :------------------------------------------------------------------------ | :---------- |
| `type`                   | "all" . "hidden" / "wishlist"                                             | None        |
| `page`                   | Integer \                                                                 | None        |
| `filters.name`           | String \                                                                  | None        |
| `filters.maxPrice`       | ("Free","under 5$","under 10$","under 20$","under 50$","No limit") \      | None        |
| `filters.yearSpan.start` | Integer \                                                                 | None        |
| `filters.yearSpan.end`   | Integer \                                                                 | None        |
| `filters.languages`      | String list \                                                             | None        |
| `filters.tags`           | String list \                                                             | None        |
| `filters.sorting`        | ("accuracy", "releaseDate", "name", "priceAsc", "priceDesc", "rating") \  | None        |

- **Response Fields:** (200 OK)

| Field                    | Type          | Description                                                                   |
| :----------------------- | :------------ | :---------------------------------------------------------------------------- |
| `success`                | True          | Wskazuje, czy żądanie się powiodło. W przypadku powodzenia wartość to `True`. |
| `games`                  | Array\<Game\> | Lista gier                                                                    |
| `games[].id`             | String        | Unikalny identyfikator gry                                                    |
| `games[].title`          | String        | Tytuł gry                                                                     |
| `games[].price`          | Decimal       | Cena gry                                                                      |
| `games[].currency`       | String        | Waluta ceny                                                                   |
| `games[].isWishList`     | Boolean       | Czy gra znajduje się na liście życzeń                                         |
| `games[].isHidden`     | Boolean       | Czy gra jest ukryta                                      |
| `games[].imgUrl`         | String        | URL obrazka gry                                                               |
| `games[].steamUrl`       | String        | URL strony gry na Steam                                                       |
| `pagination.currentPage` | Integer       | Numer bieżącej strony                                                         |
| `pagination.totalPages`  | Integer       | Łączna liczba stron                                                           |

## POST /api/message

Wysyła pytanie do chatbota.

- **Query Parameters:**

| Parameter                | Type                                                                  | Description                     |
| :----------------------- | :-------------------------------------------------------------------- | :------------------------------ |
| `question`               | String                                                                | Pytanie użytkownika do chatbota |
| `filters.maxPrice`       | ("Free","under 5$","under 10$","under 20$","under 50$","No limit") \  | None                            |
| `filters.yearSpan.start` | Integer \                                                             | None                            |
| `filters.yearSpan.end`   | Integer \                                                             | None                            |
| `filters.languages`      | String list \                                                         | None                            |
| `filters.tags`           | String list \                                                         | None                            |

- **Response Fields:** (200 OK)

| Field                | Type          | Description                                                        |
| :------------------- | :------------ | :----------------------------------------------------------------- |
| `success`            | True          | Czy żądanie się powiodło. W przypadku powodzenia wartość to `True` |
| `response`           | String        | Odpowiedź chatbota                                                 |
| `games`              | Array\<Game\> | Lista rekomendowanych gier                                         |
| `games[].id`         | String        | Unikalny identyfikator gry                                         |
| `games[].title`      | String        | Tytuł gry                                                          |
| `games[].price`      | Decimal       | Cena gry                                                           |
| `games[].currency`   | String        | Waluta ceny                                                        |
| `games[].isWishList` | Boolean       | Czy gra znajduje się na liście życzeń                              |
| `games[].imgUrl`     | String        | URL obrazka gry                                                    |
| `games[].steamUrl`   | String        | URL strony gry na Steam                                            |

## POST /api/registration

Wysyła dane niezbędne do rejestracji

- **Query Parameters:**

| Parameter  | Type   | Description          |
| :--------- | :----- | :------------------- |
| `email`    | String | email użytkownika    |
| `password` | String | hasło użytkownika    |
| `steamid`  | String | steam ID użytkownika |

- **Response Fields:** (200 OK)

| Field     | Type | Description                                                        |
| :-------- | :--- | :----------------------------------------------------------------- |
| `success` | True | Czy żądanie się powiodło. W przypadku powodzenia wartość to `True` |

## POST /api/login

Wysyła dane niezbędne do logowania

- **Query Parameters:**

| Parameter  | Type   | Description       |
| :--------- | :----- | :---------------- |
| `email`    | String | email użytkownika |
| `password` | String | hasło użytkownika |

- **Response Fields:** (200 OK)

| Field     | Type | Description                                                        |
| :-------- | :--- | :----------------------------------------------------------------- |
| `success` | True | Czy żądanie się powiodło. W przypadku powodzenia wartość to `True` |

## POST /api/newpass

Wysyła nowe hasło użytkownika

- **Query Parameters:**

| Parameter  | Type   | Description            |
| :--------- | :----- | :--------------------- |
| `password` | String | nowe hasło użytkownika |

- **Response Fields:** (200 OK)

| Field     | Type | Description                                                        |
| :-------- | :--- | :----------------------------------------------------------------- |
| `success` | True | Czy żądanie się powiodło. W przypadku powodzenia wartość to `True` |

## POST /api/newid

Wysyła nowe steam id użytkownika

- **Query Parameters:**

| Parameter | Type   | Description               |
| :-------- | :----- | :------------------------ |
| `steamid` | String | nowe steam id użytkownika |

- **Response Fields:** (200 OK)

| Field     | Type | Description                                                        |
| :-------- | :--- | :----------------------------------------------------------------- |
| `success` | True | Czy żądanie się powiodło. W przypadku powodzenia wartość to `True` |

## Error Responses

- **Error Fields:**

| Field     | Type   | Description                               |
| :-------- | :----- | :---------------------------------------- |
| `success` | False  | W przypadku błędu zawsze zwraca `False`.  |
| `error`   | String | Kod błędu (np. `INVALID_QUERY_PARAMETER`) |
| `message` | String | Czytelny dla człowieka opis błędu         |

### Error codes

- INVALID_QUERY_PARAMETER - opis
- INVALID_QUERY_PARAMETER - opis
- INVALID_QUERY_PARAMETER - opis
- INVALID_QUERY_PARAMETER - opis
- INVALID_QUERY_PARAMETER - opis
- INVALID_QUERY_PARAMETER - opis
