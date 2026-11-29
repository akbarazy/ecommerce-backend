# DATABASE DIAGRAM

```mermaid
erDiagram
    USER {
        BIGINT id PK
        VARCHAR name
        VARCHAR email UK
        VARCHAR password
        VARCHAR phone
        TEXT address
        VARCHAR role
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    CATEGORY {
        BIGINT id PK
        VARCHAR name UK
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    PRODUCT {
        BIGINT id PK
        BIGINT category_id FK
        VARCHAR name
        TEXT description
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    PRODUCT_OPTION {
        BIGINT id PK
        BIGINT product_id FK
        VARCHAR name
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    PRODUCT_VARIANT {
        BIGINT id PK
        BIGINT product_id FK
        VARCHAR sku UK
        DECIMAL price
        INT stock
        DECIMAL weight
        VARCHAR image_url
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    VARIANT_OPTION {
        BIGINT id PK
        BIGINT variant_id FK
        BIGINT option_id FK
        VARCHAR value
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    CART_ITEM {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT variant_id FK
        INT quantity
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    ORDER {
        BIGINT id PK
        BIGINT user_id FK
        VARCHAR order_number UK
        DECIMAL total_price
        VARCHAR status
        TEXT shipping_address
        TIMESTAMP created_at
        TIMESTAMP updated_at
    }

    ORDER_ITEM {
        BIGINT id PK
        BIGINT order_id FK
        BIGINT variant_id FK
        VARCHAR product_name
        VARCHAR variant_attributes
        INT quantity
        DECIMAL price_at_purchase
        TIMESTAMP created_at
    }

    BLACKLISTED_TOKEN {
        BIGINT id PK
        VARCHAR token UK
        TIMESTAMP expiry_date
    }

    USER ||--o{ CART_ITEM : ""
    USER ||--o{ ORDER : ""
    CATEGORY ||--o{ PRODUCT : ""
    PRODUCT ||--|{ PRODUCT_OPTION : ""
    PRODUCT ||--|{ PRODUCT_VARIANT : ""
    PRODUCT_OPTION ||--o{ VARIANT_OPTION : ""
    PRODUCT_VARIANT ||--|{ VARIANT_OPTION : ""
    PRODUCT_VARIANT ||--o{ CART_ITEM : ""
    ORDER ||--|{ ORDER_ITEM : ""
    PRODUCT_VARIANT ||--o{ ORDER_ITEM : ""
```