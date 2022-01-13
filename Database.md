The Database used by the JMT Server is [PostgreSQL](https://www.postgresql.org/). And the ORM used is [Prisma](https://www.prisma.io/).

The Pisma Schema can be found on [`prisma/schema.prisma`](https://github.com/JMT-Inventory/jmt-server/blob/main/prisma/schema.prisma).

## Tables

### Products

column | type | description
--- | --- | ---
id | uuid | Unique identifier
name | string | Product name
sku | string | SKU Code
description | string | Product description
brand | [Brand](#brands) | Product brand
brandId | string | Product brand id
storage | [Storage](#storages) | Product storage
categories | [Category](#categories)[] | Product categories
amount | int | Amount of product
createdAt | timestamp | Product creation date
updatedAt | timestamp | Product update date

### Brands

column | type | description
--- | --- | ---
id | uuid | Unique identifier
name | string | Brand name
description | string | Brand description
website | string | Brand website
products | [Product](#products)[] | Products
createdAt | timestamp | Brand creation date
updatedAt | timestamp | Brand update date

### Storages

column | type | description
--- | --- | ---
id | uuid | Unique identifier
name | string | Storage name
description | string | Storage description
products | [Product](#products)[] | Products in storage
createdAt | timestamp | Storage creation date
updatedAt | timestamp | Storage update date

### Categories

column | type | description
--- | --- | ---
id | uuid | Unique identifier
name | string | Category name
description | string | Category description
products | [Product](#products)[] | Products in category
createdAt | timestamp | Category creation date
updatedAt | timestamp | Category update date

### Providers

column | type | description
--- | --- | ---
id* | uuid | Unique identifier
name* | string | Provider name
description | string | Provider description
email | string | Provider email
phone | string | Provider phone
website | string | Provider website
created_at* | timestamp | Provider creation date
updated_at* | timestamp | Provider update date

### Product Entry

column | type | description
--- | --- | ---
id* | uuid | Unique identifier
product* | [Product](#products) | Product
amount* | int | Amount of product
price* | float | Price of product
provider* | [Provider](#providers) | Provider
date* | timestamp | Entry date

### Products Exit

column | type | description
--- | --- | ---
id* | uuid | Unique identifier
product* | [Product](#products) | Product
amount* | int | Amount of product
date* | timestamp | Exit date