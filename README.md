# Sports Store Order Service

Checkout and order-history service for Sports Store. It coordinates the cart, catalogue, and mock payment services, calculates shipping, records an order, and updates stock.

## System role

The gateway forwards `/api/orders` requests here on port `8004`. During checkout, this service reads the user's cart, checks catalogue stock, requests an idempotent payment, decrements stock, clears the cart, and writes to the `order_db` MongoDB database. This coordination is implemented in `orchestrator.py` and its HTTP clients in `clients.py`.

## Stack and layout

- Python, FastAPI, Uvicorn, HTTPX, Motor, Pydantic, PyJWT, and Prometheus instrumentation.
- `routes/orders.py`: checkout, history, and order details.
- `orchestrator.py` and `clients.py`: checkout workflow and service calls.
- `models.py`, `database.py`, and `security.py`: domain, persistence, and authentication.
- `tests/`: pytest suite. `.github/workflows/`: CI and delivery. `review_runner/`: [optional AI review](review_runner/README.md).

## Configuration

| Variable | Purpose | Example/default |
| --- | --- | --- |
| `MONGO_URI` | MongoDB connection | `mongodb://localhost:27017` |
| `JWT_SECRET` | Verifies user tokens | local placeholder only |
| `CART_URL` | Cart service | `http://localhost:8003` |
| `CATALOG_URL` | Catalog service | `http://localhost:8002` |
| `PAYMENT_URL` | Payment service | `http://localhost:8005` |
| `SHIPPING_FLAT_RATE` | Shipping amount | `5.00` |
| `FREE_SHIPPING_THRESHOLD` | Subtotal that makes shipping free | `100` |

Copy `.env.example` to `.env`. `OPENROUTER_*` is unrelated to runtime and configures only the review runner. Never commit production secrets.

## Run locally

Prerequisites: Python 3, MongoDB, and the cart, catalogue, and payment services. [sports-store-local](https://github.com/Deploy-On-Friday2-0/sports-store-local) starts all dependencies.

```bash
python -m venv .venv
source .venv/bin/activate       # PowerShell: .\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
cp .env.example .env
uvicorn main:app --reload --port 8004
```

OpenAPI is at `http://localhost:8004/docs`.

## API

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/orders/checkout` | Complete checkout |
| `GET` | `/api/orders` | List the user's orders |
| `GET` | `/api/orders/{order_number}` | Read one order |
| `GET` | `/health`, `/metrics` | Health and metrics |

## Checks, Docker, and delivery

```bash
ruff check .
pytest
python -m pip check
docker build -t sports-store-order-service:local .
docker run --rm -p 8004:8004 --env-file .env sports-store-order-service:local
```

`PR Quality and Security` runs branch, Ruff, pytest, dependency, Gitleaks, Checkov, and Trivy checks. `Publish Production Image` pushes to Amazon ECR and updates [sports-store-deployments](https://github.com/Deploy-On-Friday2-0/sports-store-deployments), which Argo CD reconciles.

## Troubleshooting and security

- Checkout failures identify a downstream service; confirm each `*_URL` and its `/health` endpoint.
- `401` means the JWT is absent or invalid. Use the same strong `JWT_SECRET` across all backends.
- The payment service is a deterministic mock, not a real processor. See its README before interpreting declines.
- Follow [CONTRIBUTING.md](CONTRIBUTING.md); infrastructure belongs in [sports-store-infrastructure](https://github.com/Deploy-On-Friday2-0/sports-store-infrastructure).
