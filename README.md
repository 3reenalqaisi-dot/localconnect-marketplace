# LocalConnect

LocalConnect is a local shopping marketplace built with ASP.NET Core MVC and SQL Server. Store owners can publish a storefront, upload product photos, and manage their catalogs. Customers can search for stores, filter them by price range, and place an order through a shopping cart.

## Marketplace workflow

| Role | What you can do |
|---|---|
| Store owner | Create a store profile with a location, contact details, and a price range. Add products with photos and prices, edit listings, or remove products from the catalog. |
| Customer | Browse stores, search or filter by price range, open a product catalog, and add items to your cart. At checkout, the application creates an order and records its line items. |

Each order item stores the product name, unit price, and quantity at the time of purchase. This preserves the purchase details even if the owner later updates the listing.

## Run locally

### Prerequisites

- A .NET SDK compatible with the target framework in the project's `.csproj` file
- A local or accessible SQL Server instance
- The Entity Framework Core CLI (`dotnet ef`) compatible with EF Core 8

### Start the application

1. Open a terminal in the directory containing the `.csproj` file.
2. Check `Program.cs` and `DataBase/DBbridge.cs` for the database configuration and set the connection string for your SQL Server instance.
3. Restore dependencies, apply the included migrations, and start the application.

```bash
dotnet restore
dotnet ef database update
dotnet run
```

Open the local URL printed in the terminal.

### Try the shopping flow

Register a store-owner account, create a storefront, and add a product with a photo and price. Then sign in with a customer account, find the store, add the product to your cart, and check out.

## Data model

| Entity | Purpose |
|---|---|
| `UsersProp` | Stores account details and the user's role. |
| `Stores` | Links a storefront to its owner and records its description, image, location, price range, and contact details. |
| `Product` | Links a product to its store and records its name, description, price, and image. |
| `CartItem` | Associates a product in the shopping cart with a user. |
| `Order` | Records the order date, status, total amount, and associated line items. |
| `OrderItem` | Captures the product name, unit price, and quantity for an order at checkout. |

## Repository structure

```text
LocalConnect1/
├── Controllers/
│   ├── CartController.cs
│   ├── HomeController.cs
│   ├── ProductsController.cs
│   ├── StoresController.cs
│   └── WelcomeController.cs
├── DataBase/
│   └── DBbridge.cs
├── Models/
│   ├── CartItem.cs
│   ├── Order.cs
│   ├── OrderItem.cs
│   ├── Product.cs
│   ├── Stores.cs
│   └── UsersProp.cs
├── Migrations/
├── Views/
├── wwwroot/
└── Program.cs
```

## Technology stack

| Layer | Technologies |
|---|---|
| Application | C#, ASP.NET Core MVC |
| User interface | Razor views, HTML, CSS, JavaScript |
| Data access | Entity Framework Core 8 |
| Database | SQL Server |

## Potential AI extensions

- **Product recommendations** — Suggest related items using product descriptions and purchase history.
- **Semantic search** — Match a customer's query to relevant products or storefronts even when the wording differs.
- **Demand forecasting** — Use order dates and quantities to estimate future demand for individual products.
- **Listing moderation** — Flag product descriptions or images for review before publication.
