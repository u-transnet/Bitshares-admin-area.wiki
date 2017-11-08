## get_asset
#### Описание
Получить данные по активу.
#### Параметры
* is_testnet (bool) [required] - флаг testnet/production
* ticker (string) [required] - тикер
<details>
<summary>Пример запроса</summary>
<pre>
{
  "is_testnet": true,
  "ticker": "TESTDEV"
}
</pre>
</details>
<details>
<summary>Пример ответа</summary>
<pre>
{
  "id": "1.3.362",
  "symbol": "TESTDEV",
  "precision": 4,
  "issuer": "1.2.3973",
  "options": {
    "max_supply": 100000000,
    "market_fee_percent": 0,
    "max_market_fee": 2,
    "issuer_permissions": 79,
    "flags": 2,
    "core_exchange_rate": {
      "base": {
        "amount": 100000,
        "asset_id": "1.3.0"
      },
      "quote": {
        "amount": 100000,
        "asset_id": "1.3.362"
      }
    },
    "whitelist_authorities": [
      "1.2.3973"
    ],
    "blacklist_authorities": [
      "1.2.3977"
    ],
    "whitelist_markets": [
    ],
    "blacklist_markets": [
    ],
    "description": "{\"main\":\"\",\"market\":\"\"}",
    "extensions": [
    ]
  },
  "dynamic_asset_data_id": "2.3.362"
}
</pre>
</details>

## add_authorities
#### Описание
Добавить аккауты в черный/белый список.
#### Параметры
* is_testnet (bool) [required] - флаг testnet/production
* owner_wif (string) [required] - owner private key эмитента
* ticker (string) [required] - тикер
* list_type (string) [required] - тип списка white_list/black_list
* authorities (string array) [required] - массив id/name аккаунтов для занесения в черный/белый список
<details>
<summary>Пример запроса</summary>
<pre>
{
  "isTestnet": true,
  "ticker": "TESTDEVV",
  "list_type": "whitelist",
  "authorities": [
    "testdev4"
  ],
  "owner_wif": "5JGu6HGDReuT8esoSznB43StL7ZqJKnEkn5vhDrz1QC8CUUcRFA"
}
</pre>
</details>
<details>
<summary>Пример ответа</summary>
<pre>
{
  "id": "1.3.408",
  "symbol": "TESTDEVV",
  "precision": 4,
  "issuer": "1.2.4369",
  "options": {
    "max_supply": 1000000000,
    "market_fee_percent": 0,
    "max_market_fee": 0,
    "issuer_permissions": 79,
    "flags": 2,
    "core_exchange_rate": {
      "base": {
        "amount": 100000,
        "asset_id": "1.3.0"
      },
      "quote": {
        "amount": 10000,
        "asset_id": "1.3.408"
      }
    },
    "whitelist_authorities": [
      "1.2.3973",
      "1.2.3976"
    ],
    "blacklist_authorities": [
    ],
    "whitelist_markets": [
    ],
    "blacklist_markets": [
    ],
    "description": "{\"main\":\"\",\"market\":\"\"}",
    "extensions": [
    ]
  },
  "dynamic_asset_data_id": "2.3.408"
}
</pre>
</details>

## add_markets
#### Описание
Добавить тикеры в черный/белый список.
#### Параметры
* is_testnet (bool) [required] - флаг testnet/production
* owner_wif (string) [required] - owner private key эмитента
* ticker (string) [required] - тикер
* list_type (string) [required] - тип списка white_list/black_list
* authorities (string array) [required] - массив id/name тикеров для занесения в черный/белый список
<details>
<summary>Пример запроса</summary>
<pre>
{
  "isTestnet": true,
  "ticker": "TESTDEVV",
  "list_type": "whitelist",
  "authorities": [
    "TESTDEV"
  ],
  "owner_wif": "5JGu6HGDReuT8esoSznB43StL7ZqJKnEkn5vhDrz1QC8CUUcRFA"
}
</pre>
</details>
<details>
<summary>Пример ответа</summary>
<pre>
{
  "id": "1.3.408",
  "symbol": "TESTDEVV",
  "precision": 4,
  "issuer": "1.2.4369",
  "options": {
    "max_supply": 1000000000,
    "market_fee_percent": 0,
    "max_market_fee": 0,
    "issuer_permissions": 79,
    "flags": 2,
    "core_exchange_rate": {
      "base": {
        "amount": 100000,
        "asset_id": "1.3.0"
      },
      "quote": {
        "amount": 10000,
        "asset_id": "1.3.408"
      }
    },
    "whitelist_authorities": [
      "1.2.3973",
      "1.2.3976"
    ],
    "blacklist_authorities": [
    ],
    "whitelist_markets": [
      "1.3.362"
    ],
    "blacklist_markets": [
    ],
    "description": "{\"main\":\"\",\"market\":\"\"}",
    "extensions": [
    ]
  },
  "dynamic_asset_data_id": "2.3.408"
}
</pre>
</details>

## remove_authorities
#### Описание
Удалить аккаунты из черного/белого списка.
#### Параметры
* is_testnet (bool) [required] - флаг testnet/production
* owner_wif (string) [required] - owner private key эмитента
* ticker (string) [required] - тикер
* list_type (string) [required] - тип списка white_list/black_list
* authorities (string array) [required] - массив id/name аккаунтов для удаления из черного/белого списка
<details>
<summary>Пример запроса</summary>
<pre>
{
  "isTestnet": true,
  "ticker": "TESTDEVV",
  "list_type": "whitelist",
  "authorities": [
    "1.2.3973"
  ],
  "owner_wif": "5JGu6HGDReuT8esoSznB43StL7ZqJKnEkn5vhDrz1QC8CUUcRFA"
}
</pre>
</details>
<details>
<summary>Пример ответа</summary>
<pre>
{
  "id": "1.3.408",
  "symbol": "TESTDEVV",
  "precision": 4,
  "issuer": "1.2.4369",
  "options": {
    "max_supply": 1000000000,
    "market_fee_percent": 0,
    "max_market_fee": 0,
    "issuer_permissions": 79,
    "flags": 2,
    "core_exchange_rate": {
      "base": {
        "amount": 100000,
        "asset_id": "1.3.0"
      },
      "quote": {
        "amount": 10000,
        "asset_id": "1.3.408"
      }
    },
    "whitelist_authorities": [
      "1.2.3976"
    ],
    "blacklist_authorities": [
    ],
    "whitelist_markets": [
      "1.3.362"
    ],
    "blacklist_markets": [
    ],
    "description": "{\"main\":\"\",\"market\":\"\"}",
    "extensions": [
    ]
  },
  "dynamic_asset_data_id": "2.3.408"
}
</pre>
</details>

## remove_markets
#### Описание
Удалить тикеры из черного/белого списка.
#### Параметры
* is_testnet (bool) [required] - флаг testnet/production
* owner_wif (string) [required] - owner private key эмитента
* ticker (string) [required] - тикер
* list_type (string) [required] - тип списка white_list/black_list
* authorities (string array) [required] - массив id/name тикеров для удаления из черного/белого списка
<details>
<summary>Пример запроса</summary>
<pre>
{
  "isTestnet": true,
  "ticker": "TESTDEVV",
  "list_type": "whitelist",
  "authorities": [
    "1.3.362"
  ],
  "owner_wif": "5JGu6HGDReuT8esoSznB43StL7ZqJKnEkn5vhDrz1QC8CUUcRFA"
}
</pre>
</details>
<details>
<summary>Пример ответа</summary>
<pre>
{
  "id": "1.3.408",
  "symbol": "TESTDEVV",
  "precision": 4,
  "issuer": "1.2.4369",
  "options": {
    "max_supply": 1000000000,
    "market_fee_percent": 0,
    "max_market_fee": 0,
    "issuer_permissions": 79,
    "flags": 2,
    "core_exchange_rate": {
      "base": {
        "amount": 100000,
        "asset_id": "1.3.0"
      },
      "quote": {
        "amount": 10000,
        "asset_id": "1.3.408"
      }
    },
    "whitelist_authorities": [
      "1.2.3976"
    ],
    "blacklist_authorities": [
    ],
    "whitelist_markets": [
    ],
    "blacklist_markets": [
    ],
    "description": "{\"main\":\"\",\"market\":\"\"}",
    "extensions": [
    ]
  },
  "dynamic_asset_data_id": "2.3.408"
}
</pre>
</details>