# Diagrama Entidade Relacionamento (ER)

```mermaid
erDiagram
    USER ||--o{ CATEGORY : "Cria"
    USER ||--o{ ACCOUNT : "Cadastra"
    CATEGORY ||--o{ TRANSACTION : "Caracteriza"
    TRANSACTION }o--|| ACCOUNT : "Realiza"
    ACCOUNT ||--o{ FIXED_INCOME_INVEST : "Detém"
    ACCOUNT ||--o{ FIXED_INCOME_REDEMPTION : "Recebe"
    FIXED_INCOME_INVEST ||--o{ FIXED_INCOME_REDEMPTION : "Realiza"
    STOCK_ASSET ||--o{ STOCK_OPERATION : "Identifica"
    ACCOUNT ||--o{ STOCK_OPERATION : "Origem da aplicação"
    ACCOUNT ||--o{ STOCK_OPERATION : "Custódia"
    STOCK_ASSET ||--o{ STOCK_CUSTODY_TRANSFER : "Identifica"
    ACCOUNT ||--o{ STOCK_CUSTODY_TRANSFER : "Origem"
    ACCOUNT ||--o{ STOCK_CUSTODY_TRANSFER : "Destino"
    USER {
        bigint id PK
        varchar name 
        varchar email
        varchar password
        timestamp created_at
        timestamp updated_at
    }
    CATEGORY {
        bigint id PK
        bigint user_id FK
        enum type "entrada | saida"
        varchar name
        boolean archived
        timestamp created_at
        timestamp updated_at
    }
    ACCOUNT {
        bigint id PK
        bigint user_id FK
        enum type "corrente | poupanca | carteira | investimento"
        varchar name
        numeric initial_balance
        boolean archived
        date reference_date
        timestamp created_at
        timestamp updated_at
    }
    TRANSACTION {
        bigint id PK
        bigint category_id FK
        bigint account_id FK
        enum type "entrada | saida"
        varchar description
        numeric value
        date date
        timestamp created_at
        timestamp updated_at
    }
    FIXED_INCOME_INVEST {
        bigint id PK
        bigint account_id FK
        enum type "CDB | LCI | LCA"
        enum modality "pre-fixado | pos-fixado"
        enum yield_type "CDI | PREFIXED"
        numeric percentage
        numeric application_amount
        date application_date
        date maturity_date
        timestamp created_at
        timestamp updated_at
    }
    FIXED_INCOME_REDEMPTION {
        bigint id PK
        bigint fixed_income_id FK
        bigint destination_account_id FK
        numeric redemption_amount
        date redemption_date
        timestamp created_at
        timestamp updated_at
    }
    STOCK_ASSET {
        bigint id PK
        varchar ticker
        varchar name
        enum asset_type "STOCK | ETF"
        timestamp created_at
        timestamp updated_at
    }
    STOCK_OPERATION {
        bigint id PK
        bigint stock_asset_id FK
        bigint financial_account_id FK
        bigint custody_account_id FK
        enum operation_type "Compra | Venda | Posição inicial"
        numeric quantity
        numeric unit_price
        numeric operational_costs
        date operation_date
        timestamp created_at
        timestamp updated_at
    }
    STOCK_CUSTODY_TRANSFER {
        bigint id PK
        bigint asset_id FK
        bigint source_account_id FK
        bigint destination_account_id FK
        numeric quantity
        date transfer_date
        timestamp created_at
        timestamp updated_at
    }
```