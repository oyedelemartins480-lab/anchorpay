<div align="center">

<img src="docs/banner.svg" alt="AnchorPay" width="100%" />

**A persistent virtual-account layer on top of Nomba's API, so businesses can give every customer one account number that never changes.**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/DRF-A30000?style=for-the-badge&logo=django&logoColor=white" alt="Django REST Framework" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white" alt="Railway" />
</p>

🏆 Built for the **Nomba x DevCareer Hackathon 2026**, Infrastructure Track

[Problem](#the-problem) · [How it works](#how-it-works) · [API](#api) · [Run locally](#run-locally) · [Roadmap](#roadmap)

</div>

---

## The problem

Nomba's virtual accounts are **temporary**: they expire, and the sandbox caps how many each user can hold. But the businesses that rely on dedicated virtual accounts (marketplaces, subscription platforms, savings apps, escrow services) need each customer to keep **one stable account number for the whole relationship**.

Without that, a business either hits account limits at scale, or has to keep issuing new account numbers and telling customers about them. That leads to missed payments, broken trust and reconciliation errors.

## The solution

AnchorPay sits between the business and Nomba as middleware and gives every customer a **permanent, logical account identity**. The real Nomba account behind it can expire and be replaced; the customer's identity, balance and history stay the same.

| | What it does |
|---|---|
| 🔁 **Persistent accounts** | When a Nomba account nears expiry, AnchorPay issues a replacement and remaps it to the same permanent identity. Old accounts are kept for audit. |
| 🧾 **Webhook reconciliation** | Every Nomba payment webhook is matched to the right permanent account, the balance is updated, and duplicate deliveries are ignored. |
| 🔌 **REST API** | Businesses create accounts, check balances and read transaction history using an API key. |
| 📊 **Dashboard** | A live view of every persistent account, its current Nomba account number and its balance. |

<p align="center">
  <img src="docs/screenshots/dashboard.png" alt="AnchorPay dashboard listing customers, balances and their active account numbers" width="100%" />
</p>

## How it works

### Data model

```mermaid
erDiagram
    PersistentAccount ||--o{ NombaAccount : "maps to (renewable)"
    PersistentAccount ||--o{ Transaction : "owns"
    NombaAccount ||--o{ Transaction : "received on"
    PersistentAccount {
        uuid id PK
        string customer_name
        string customer_email
        decimal balance
    }
    NombaAccount {
        string nomba_account_number
        string nomba_account_reference
        bool is_active
        datetime expires_at
    }
    Transaction {
        decimal amount
        string reference UK
        string status
        json raw_webhook_payload
    }
```

- **PersistentAccount** is the permanent, business-facing customer identity.
- **NombaAccount** is the real, expiring Nomba account currently mapped to it. Only one is active at a time; old ones are kept, not deleted.
- **Transaction** is every reconciled payment, linked to both the permanent account and the Nomba account it arrived on. The raw webhook payload is stored for audit, and the unique `reference` is what blocks double-crediting.

### Payment reconciliation

```mermaid
sequenceDiagram
    participant C as Customer
    participant N as Nomba
    participant A as AnchorPay
    participant DB as PostgreSQL
    C->>N: Transfers money to account no.
    N->>A: POST /webhooks/nomba/ (payment_success)
    A->>DB: Find the ACTIVE NombaAccount for that number
    alt Unknown or inactive account
        A-->>N: 404, rejected
    else Reference already processed
        A-->>N: 200, "already processed" (no double credit)
    else New payment
        A->>DB: Create Transaction (+ raw payload)
        A->>DB: Credit PersistentAccount balance
        A-->>N: 200, "processed"
    end
```

### Account renewal

`python manage.py renew_accounts` checks every active Nomba account. Any account within 2 days of expiry gets a fresh Nomba account; the old one is marked inactive, and the new one is linked to the same `PersistentAccount`. Customers keep the same AnchorPay identity throughout.

## API

All endpoints except the webhook need an `X-API-Key` header.

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/accounts/` | Create a persistent account (also creates a live Nomba virtual account) |
| `GET` | `/api/accounts/list/` | List all persistent accounts |
| `GET` | `/api/accounts/<uuid>/` | One account, with its Nomba accounts and transactions |
| `POST` | `/webhooks/nomba/` | Receives payment notifications from Nomba |
| `GET` | `/` | Dashboard |

<details>
<summary><b>Example: create an account</b></summary>

```bash
curl -X POST https://<your-host>/api/accounts/ \
  -H "X-API-Key: $ANCHORPAY_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"customer_name": "Adaeze Okafor", "customer_email": "ada@shop.ng"}'
```

```json
{
  "id": "eade5a50-9d6b-4ab4-8ccf-4f021f3287ca",
  "customer_name": "Adaeze Okafor",
  "customer_email": "ada@shop.ng",
  "balance": "0.00",
  "nomba_accounts": [
    { "nomba_account_number": "9407788120", "is_active": true, "expires_at": null }
  ],
  "transactions": []
}
```
</details>

<details>
<summary><b>Example: what the webhook returns</b></summary>

| Situation | Response |
|---|---|
| New `payment_success` for an active account | `200 {"status": "processed"}` |
| Same `transactionId` delivered again | `200 {"status": "already processed"}` |
| Account number not found or inactive | `404 {"error": "No matching active account found"}` |
| Any other event type | `200 {"status": "ignored, not a payment event"}` |
</details>

## Security notes

- Secrets (Nomba credentials, Django secret key, database URL, API key) come from environment variables and are never committed.
- External API endpoints require a valid `X-API-Key` header.
- The webhook is CSRF-exempt (Nomba is a server, not a browser), but it only credits **active, known** accounts and rejects duplicate transaction references.
- **Known limitation:** HMAC signature verification of Nomba webhooks is planned rather than implemented, due to the hackathon timeline.

## Run locally

```bash
git clone https://github.com/oyedelemartins480-lab/anchorpay.git
cd anchorpay
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file:

```dotenv
DJANGO_SECRET_KEY=change-me
DEBUG=True
ANCHORPAY_API_KEY=pick-a-long-random-key
# Either a full DATABASE_URL (sqlite works for local testing)...
DATABASE_URL=sqlite:///db.sqlite3
# ...or DB_USER / DB_PASSWORD / DB_HOST / DB_PORT / DB_NAME for PostgreSQL
# plus your Nomba sandbox credentials
```

```bash
python manage.py migrate
python manage.py runserver
```

Deployment runs on Railway via the `Procfile` (migrate → collectstatic → gunicorn).

## Project structure

```
accounts/
  models.py          PersistentAccount, NombaAccount, Transaction
  nomba_client.py    Nomba auth, virtual account creation, renewal logic
  views.py           REST API, webhook reconciliation, dashboard
  serializers.py     nested account → Nomba accounts + transactions
  management/commands/
    renew_accounts.py   renews accounts close to expiry
config/              Django settings, URLs, WSGI
```

## Roadmap

- [ ] HMAC signature verification for Nomba webhooks
- [ ] Scheduled renewals (Celery + Redis) instead of running the command by hand
- [ ] Store each Nomba account's expiry date when it's created, so renewal can run on it
- [ ] Atomic balance updates (`select_for_update` / `F()` expressions) for concurrent webhooks
- [ ] Automated tests for reconciliation and renewal
- [ ] Rate limiting and request logging for API consumers
- [ ] Multi-currency support

---

<div align="center">

Built by **[Martins Oyedele](https://github.com/oyedelemartins480-lab)** and team, University of Lagos

<img src="docs/footer.svg" width="100%" alt="" />

</div>
