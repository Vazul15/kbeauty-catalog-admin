# K-Beauty Catalog Admin

I built MyKBeauty, a catalog and inventory admin tool for a Korean skincare shop. Staff can edit a product, set a price for each pack size, and record incoming stock by lot and expiry date.

**Source code:** [Products API (Go)](https://github.com/Vazul15/go-be-products) · [Inventory API (Go)](https://github.com/Vazul15/go-be-inventory) · [BFF (Go)](https://github.com/Vazul15/go-BFF) · [Admin UI (Next.js)](https://github.com/Vazul15/beauty-admin-UI) · [Shared Go libraries](#go-libraries-i-built)

I split the Go backend into separate services for catalog and stock: Products owns descriptions and prices, while Inventory tracks how many units of each pack are available to sell. A third Go service combines their data for the Next.js dashboard, so staff can see prices and availability together without keeping a second stock count.

**Containers, build & observability**

[![Podman](https://img.shields.io/badge/Podman-703891?logo=podman&logoColor=white)](https://podman.io/)
[![Dockerfile](https://img.shields.io/badge/Dockerfile-1769A8?logo=docker&logoColor=white)](https://docs.docker.com/reference/dockerfile/)
[![GNU Make](https://img.shields.io/badge/GNU_Make-555555?logo=gnu&logoColor=white)](https://www.gnu.org/software/make/)
[![Prometheus](https://img.shields.io/badge/Prometheus-B83A20?logo=prometheus&logoColor=white)](https://prometheus.io/)

Each component has a Dockerfile. Make targets in the BFF, Inventory, and Admin UI repositories build and run images with Podman. Products and the BFF expose Prometheus metrics at `/metrics` on their management listeners.

**Backend & data**

[![Go](https://img.shields.io/badge/Go-006D77?logo=go&logoColor=white)](https://go.dev/)
[![Gin](https://img.shields.io/badge/Gin-00658A?logo=gin&logoColor=white)](https://gin-gonic.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-416581?logo=postgresql&logoColor=white)](https://www.postgresql.org/)

Products and Inventory use [Goose](https://github.com/pressly/goose) for schema migrations and [sqlc](https://sqlc.dev/) to generate typed Go methods from SQL queries.

**Admin frontend**

[![Next.js](https://img.shields.io/badge/Next.js-222222?logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-245C96?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-075985?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

<a href="./pics/catalog.png"><img src="./pics/catalog.png" width="600" alt="MyKBeauty overview: three products, 24 available units, and one out-of-stock sunscreen"></a>

_The Beauty of Joseon sunscreen is still listed in the catalog even though its available stock is zero._

**Scope:** Working admin prototype. Checkout and payments are outside this project. [Source repositories](#how-the-pieces-fit-together) · [Go architecture](#go-backend-architecture) · [Tests and recovery](#what-i-tested)

## Inside the admin

### Product or pack?

The Anua cleansing oil has one description and two prices: HUF 3,990 for 100 ml and HUF 7,490 for 200 ml. I modeled each size as a **pack** with its own SKU and price rather than duplicating the product. A draft can exist without packs; an active product becomes visible in the public catalog once it has an active pack.

<a href="./pics/editProduct-product-preview.png"><img src="./pics/editProduct-product-preview.png" width="440" alt="Anua cleansing oil preview with prices for the 100 ml and 200 ml packs"></a>

<details>
<summary>Inside the product editor: metadata shared by all packs</summary>

<a href="./pics/editProduct.png"><img src="./pics/editProduct.png" width="440" alt="COSRX cream editor with category, product type, descriptions, gallery, and skin types"></a>

</details>

### Receive stock against a pack

The warehouse view picks up the out-of-stock sunscreen from the dashboard. The operator selects its 50 ml pack and enters the number of units received, the lot code, and the expiry date. The receipt references the pack ID: **50 ml is the size of one unit, not the quantity delivered.** The screenshot shows the form before submission.

<a href="./pics/boj.png"><img src="./pics/boj.png" width="440" alt="Beauty of Joseon stock receipt form with the 50 ml SKU selected and empty quantity, lot, and expiry fields"></a>

<details>
<summary>Receiving a COSRX lot from the catalog</summary>

<a href="./pics/addLot.png"><img src="./pics/addLot.png" width="440" alt="Add lot dialog opened from the COSRX product row, with fields for received units and purchase cost"></a>

</details>

## How the pieces fit together

The browser talks to Next.js. Its server forwards admin requests to the Go backend for frontend (BFF), keeping the Products admin token out of the browser. To build the overview, the BFF combines product metadata from Products with sellable quantities from Inventory. Products doesn't keep a second stock count.

```mermaid
flowchart LR
	browser["Admin browser"] --> ui["Admin UI<br/>Next.js server"]
	ui --> bff["BFF<br/>Go / Gin"]
	bff -->|Catalog and prices| products["Products"]
	bff -->|Receipts and availability| inventory["Inventory"]
	products --> db[("PostgreSQL")]
	inventory --> db
```

| Component                                                       | Responsibility                                                             | GitHub repository                            |
| --------------------------------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------- |
| [Admin UI](https://github.com/Vazul15/beauty-admin-UI)          | Sign-in, catalog browsing, product editing, and stock receipt entry.       | <https://github.com/Vazul15/beauty-admin-UI> |
| [Backend for frontend (BFF)](https://github.com/Vazul15/go-BFF) | Gives the UI one API for workflows that span Products and Inventory.       | <https://github.com/Vazul15/go-BFF>          |
| [Products](https://github.com/Vazul15/go-be-products)           | Owns product metadata, packs, prices, and the rules for public visibility. | <https://github.com/Vazul15/go-be-products>  |
| [Inventory](https://github.com/Vazul15/go-be-inventory)         | Owns stock receipts, lot expiry dates, and sellable quantities per pack.   | <https://github.com/Vazul15/go-be-inventory> |

### Go libraries I built

I wrote these libraries so the BFF, Products, and Inventory could share their HTTP and logging code:

| Library                                                           | Responsibility                                                                                        | GitHub repository                              |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| [go-lib-restserver](https://github.com/Vazul15/go-lib-restserver) | Sets up the Gin server and records Prometheus HTTP metrics. Each service registers its own routes.    | <https://github.com/Vazul15/go-lib-restserver> |
| [go-lib-logger](https://github.com/Vazul15/go-lib-logger)         | Adds request and correlation IDs to structured `slog` records so endpoints can log errors in context. | <https://github.com/Vazul15/go-lib-logger>     |

## Go backend architecture

### Products: dependency flow

Two kinds of connector live under `internal/connector/`. The HTTP **dispatcher** turns a request into a call to product logic. The database **wrapper** exposes catalog operations that the logic can call without knowing the SQL. The diagram shows which unit depends on which, not the order of an HTTP request and response.

```mermaid
---
config: {flowchart: {nodeSpacing: 18, rankSpacing: 24, padding: 6}}
---
flowchart TB
	cmd["cmd/ · wiring"]
	subgraph app["internal/"]
		subgraph connectors["connector/"]
			input["HTTP dispatcher"]
			output["DB wrapper"]
		end
		logic["logic/product"]
		model["model/"]
	end

	cmd --> input
	cmd --> logic
	cmd --> output
	input -->|IProductHandler| logic
	logic -->|IRepository| output
	input -.-> model
	logic -.-> model
	output -.-> model

	classDef bootstrap fill:#20395B,color:#fff,stroke:#7594BA
	classDef adapter fill:#663552,color:#fff,stroke:#BA8CA7
	classDef business fill:#245448,color:#fff,stroke:#76A998
	classDef shared fill:#59452F,color:#fff,stroke:#B59B79
	class cmd bootstrap
	class input,output adapter
	class logic business
	class model shared
```

Each interface belongs to the unit that provides the behavior: `logic/product` defines `IProductHandler`, and `db/product_repository` defines `IRepository`. The endpoint does not import the repository, and the repository does not import the logic. Dotted arrows mean “uses types from `internal/model/`”; the model packages do not depend on either layer.

**Where to start in the code:**

- [Dependency wiring](https://github.com/Vazul15/go-be-products/blob/HEAD/cmd/init.go): how Products connects the repository, orchestrator, and HTTP endpoints at startup.
- [Catalog SQL queries](https://github.com/Vazul15/go-be-products/blob/HEAD/internal/connector/db/queries/products.sql): how the public catalog excludes drafts while the admin list includes them.

**How a request reaches the database.** I split each service into Go packages with distinct jobs. In Products, a Gin endpoint handles HTTP, `ProductOrchestrator` applies catalog rules, and `ProductRepository` runs sqlc-generated queries against PostgreSQL. At startup, `cmd/init.go` builds those units in the opposite order and passes each dependency into its consumer's constructor:

```go
queries := sqlc.New(db)
productRepository := dbadapter.NewProductRepository(db, queries)
productOrchestrator := product.MustNew(productRepository)
createProductEndpoint := postproduct.MustNewPostProductEndpoint(productOrchestrator)
```

The router receives the endpoints and admin middleware. The orchestrator accepts an `IRepository`, not a database connection, so the same constructor works with a real repository or a test stub. In the BFF, the catalog orchestrator instead receives the Products and Inventory orchestrators: it combines their results without opening either service's database.

**Configuration.** In Products, `caarlos0/env` reads service settings such as the admin token. The logger, REST server, and database connector load their own configuration; startup passes those settings to the constructors.

**Composition, not inheritance.** The list and detail responses both embed `ProductSummary`, so they share the public ID and catalog fields. The list item adds `from_price`; the detail response adds the version and packs. That reuse doesn't force a catalog listing to fetch every pack.

**What happens when a SKU already exists.** PostgreSQL rejects the insert. The repository recognizes the SKU constraint and wraps `ErrResourceConflict` with a message about the duplicate SKU. The HTTP layer matches the error with `errors.Is` and returns `409 Conflict` with that message. An unexpected database error is logged with the request context; the client gets a generic `500` instead of driver details.

## What I tested

- **Business rules without HTTP or PostgreSQL.** Products tests inject a repository stub. They check that invalid input never reaches storage and that a requested page maps to the expected offset and limit.
- **HTTP and error handling.** Endpoint tests exercise Gin handlers and check the response status, error code, and public message. A server-and-logger integration test checks that request and correlation IDs survive the trip through middleware. BFF route tests check that creating a product calls Products, not Inventory.
- **Concurrent writes in PostgreSQL.** I use a Dockerfile for the Products image and Podman for image builds and disposable PostgreSQL test containers. The integration suite applies Goose migrations and exercises catalog writes. One test holds a `FOR SHARE` lock on the active product row, then tries to acquire a conflicting lock from a second connection. This checks that archiving cannot slip between the active check and the pack insert.
- **Recovery.** I stopped PostgreSQL while Products was running. Readiness returned `503`, liveness stayed at `200`, and the same process served catalog requests again when the database came back. This was a local recovery test, not a production deployment.
