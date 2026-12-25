# Investment & Portfolio Analysis — Copilot Implementation Instructions

> **Scope**: Extend the Family Expense Tracker to support per-user investment portfolio tracking, **automatic holdings sync from brokerages** (Robinhood, E*Trade, Fidelity, Schwab) with full **connect / disconnect / refresh / reconnect lifecycle**, transaction history storage (buy/sell/dividend) for **future tax implications**, tax lot tracking, stock data aggregation, fundamental analysis metrics, and a **manual + auto-refresh** background sync pipeline — using free or cheap tools.

---

## 1. High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                       Frontend (React)                       │
│  ┌────────────┐ ┌────────────┐ ┌───────────┐ ┌───────────┐  │
│  │ Portfolio   │ │ Connect/   │ │ Refresh   │ │ Tx History│  │
│  │ Table Page  │ │ Disconnect │ │ Button +  │ │ & Tax Lot │  │
│  │ + Detail    │ │ Broker UI  │ │ Auto-Sync │ │ Viewer    │  │
│  └────────────┘ └────────────┘ └───────────┘ └───────────┘  │
└───────────────────────┬──────────────────────────────────────┘
                        │ REST API (axios)
┌───────────────────────▼──────────────────────────────────────┐
│                    Backend (FastAPI)                          │
│  ┌──────────┐  ┌─────────────┐  ┌──────────────────────────┐ │
│  │ Portfolio │  │ Broker      │  │ Background Refresh       │ │
│  │ Router    │  │ Connection  │  │ + Auto-Sync Manager      │ │
│  │           │  │ Router      │  │ (manual + webhook-based) │ │
│  └──────────┘  └──────┬──────┘  └──────────┬───────────────┘ │
│                       │                     │                │
│   ┌───────────────────▼─────────────────────▼────────────┐   │
│   │              Broker Sync Layer                       │   │
│   │  ┌─────────────┐ ┌───────────┐ ┌──────────────────┐  │   │
│   │  │ SnapTrade   │ │ Direct    │ │ CSV / Manual     │  │   │
│   │  │ (primary)   │ │ APIs      │ │ (fallback)       │  │   │
│   │  │ - positions │ │ - robin   │ │                  │  │   │
│   │  │ - activities│ │ - pyetrade│ │                  │  │   │
│   │  │ - tax lots  │ │ - schwab  │ │                  │  │   │
│   │  │ - webhooks  │ │           │ │                  │  │   │
│   │  └─────────────┘ └───────────┘ └──────────────────┘  │   │
│   └──────────────────────────────────────────────────────┘   │
│   ┌──────────────────────────────────────────────────────┐   │
│   │              Market Data Layer                       │   │
│   │  ┌──────────┐ ┌──────────┐                           │   │
│   │  │ yfinance │ │ SEC EDGAR│                           │   │
│   │  │ (prices) │ │ (fund.)  │                           │   │
│   │  └──────────┘ └──────────┘                           │   │
│   └──────────────────────────────────────────────────────┘   │
└───────────────────────┬──────────────────────────────────────┘
                        │
              ┌─────────▼──────────┐
              │     Firestore      │
              │  (portfolios,      │
              │   holdings,        │
              │   transactions,    │  ← NEW: buy/sell/dividend history
              │   stock_data,      │
              │   broker_connections│
              │   refresh_jobs)    │
              └────────────────────┘
```

### Why This Architecture

| Decision | Rationale |
|----------|-----------|
| **SnapTrade** for broker sync | Free tier (5 connections), OAuth-based (no credentials stored), covers 25+ brokers, SOC 2 Type 2 |
| **SnapTrade Activities API** | Provides full buy/sell/dividend history with price, units, trade_date, settlement_date, fee — perfect for tax tracking |
| **SnapTrade Tax Lots** | Per-position lot data (purchase date, price, cost basis, LONG/SHORT) — available on request for tax implications |
| **yfinance** for market data | Free, no API key, covers price, fundamentals, dividends |
| **SEC EDGAR** for financials | Free, official source for P/E, P/S, revenue, earnings |
| **CSV import** for holdings | Fallback when broker not supported by SnapTrade; Robinhood, E*Trade, Fidelity all export CSV |
| **Manual + auto-refresh** | Manual button for on-demand; SnapTrade webhooks for push-based position updates |
| **Store all transactions** | Persist buy/sell/dividend activities in Firestore for audit trail + future tax reporting, even if broker disconnected |
| **Background task via `asyncio`** | Avoids Celery/Redis overhead; fits Cloud Run cold-start model |
| **Per-user (not per-family)** | Investments are personal; family members shouldn't auto-see each other's portfolios |
| **Firestore** | Already in use; document model fits portfolio/holdings data well |

---

## 2. Data Models

### 2.1 Firestore Collections

#### `portfolios` (one per user)
```
{
  id: string (auto-generated)
  user_id: string (owner — Google UID)
  name: string ("My Robinhood", "Fidelity IRA", etc.)
  broker: string ("robinhood" | "etrade" | "fidelity" | "schwab" | "webull" | "interactive_brokers" | "chase" | "manual")
  data_source: string ("snaptrade" | "direct_api" | "csv" | "manual")
  broker_connection_id: string | null  // FK to broker_connections
  snaptrade_account_id: string | null  // SnapTrade account identifier
  created_at: timestamp
  updated_at: timestamp
  last_synced_at: timestamp | null
  sync_status: string ("idle" | "syncing" | "completed" | "failed")
  sync_error: string | null
  auto_sync_enabled: boolean (default: false)
  notes: string | null
}
```

#### `broker_connections` (SnapTrade or direct API connections)
```
{
  id: string (auto-generated)
  user_id: string
  provider: string ("snaptrade" | "robin_stocks" | "pyetrade" | "schwab_py")
  broker: string ("robinhood" | "etrade" | "fidelity" | "schwab" | ...)
  status: string ("active" | "disconnected" | "error" | "requires_reauth")
  
  // SnapTrade-specific fields
  snaptrade_user_id: string | null
  snaptrade_user_secret: string | null  // encrypted at rest
  snaptrade_authorization_id: string | null
  
  // Direct API-specific fields (encrypted)
  api_credentials: map | null  // encrypted; contains tokens/keys per provider
  
  // Common fields
  connected_accounts: array [ { account_id: string, account_name: string, account_type: string } ]
  last_synced_at: timestamp | null
  last_activities_synced_at: timestamp | null  // when we last pulled transaction history
  connection_error: string | null
  
  // Auto-refresh configuration
  auto_refresh_enabled: boolean (default: true)  // whether to auto-sync on webhook events
  webhook_registered: boolean (default: false)    // whether SnapTrade webhook is registered for this connection
  
  // Lifecycle tracking
  connected_at: timestamp | null
  disconnected_at: timestamp | null
  last_reauth_at: timestamp | null
  
  created_at: timestamp
  updated_at: timestamp
}
```

#### `holdings` (sub-collection of portfolio, or flat with portfolio_id)
```
{
  id: string (auto-generated)
  portfolio_id: string
  user_id: string
  ticker: string (e.g., "AAPL")
  company_name: string
  shares: number (float — supports fractional)
  average_cost_basis: number (per share)
  total_cost_basis: number (shares × avg cost)
  current_price: number | null (filled on refresh)
  current_value: number | null
  total_gain_loss: number | null
  total_gain_loss_pct: number | null
  day_change: number | null
  day_change_pct: number | null
  first_purchase_date: date | null
  last_updated: timestamp
  sector: string | null
  asset_type: string ("stock" | "etf" | "mutual_fund" | "crypto" | "bond" | "option")
  holding_period: string | null  // "short_term" (< 1 year) | "long_term" (>= 1 year) | "mixed" — auto-calculated from lots
  lots: array [  // individual purchase lots for accurate gain calc + tax tracking
    {
      purchase_date: date
      shares: number
      price_per_share: number
      total_cost: number
      cost_basis: number | null       // total cost basis for this lot (from SnapTrade tax_lots)
      current_value: number | null    // current market value of this lot
      position_type: string | null    // "LONG" or "SHORT" (from SnapTrade tax_lots)
      source: string                  // "snaptrade_tax_lot" | "snaptrade_activity" | "csv_import" | "manual"
    }
  ]
  // Data source tracking
  last_synced_from: string | null  // "snaptrade" | "robin_stocks" | "csv" | "manual"
  snaptrade_symbol_id: string | null  // SnapTrade's internal symbol ID for cross-referencing
  created_at: timestamp
  updated_at: timestamp
}
```

#### `stock_data` (shared cache — one doc per ticker)
```
{
  id: string (ticker symbol, e.g., "AAPL")
  ticker: string
  company_name: string
  sector: string
  industry: string
  market_cap: number
  current_price: number
  previous_close: number
  day_change: number
  day_change_pct: number
  fifty_two_week_high: number
  fifty_two_week_low: number
  
  // Valuation Metrics
  pe_ratio: number | null            // Trailing P/E
  forward_pe: number | null          // Forward P/E
  ps_ratio: number | null            // Price/Sales
  pb_ratio: number | null            // Price/Book
  peg_ratio: number | null           // PEG Ratio
  ev_to_ebitda: number | null        // EV/EBITDA
  
  // Profitability
  profit_margin: number | null
  operating_margin: number | null
  roe: number | null                 // Return on Equity
  roa: number | null                 // Return on Assets
  
  // Growth
  revenue_growth_yoy: number | null
  earnings_growth_yoy: number | null
  
  // Dividends
  dividend_yield: number | null
  dividend_per_share: number | null
  payout_ratio: number | null
  ex_dividend_date: date | null
  
  // Financial Health
  debt_to_equity: number | null
  current_ratio: number | null
  free_cash_flow: number | null
  
  // Analyst
  analyst_target_price: number | null
  analyst_recommendation: string | null  // "buy", "hold", "sell"
  number_of_analysts: number | null
  
  // Meta
  last_updated: timestamp
  data_source: string ("yfinance" | "edgar" | "combined")
  currency: string
}
```

#### `transactions` (buy/sell/dividend activity history — for tax tracking)
```
{
  id: string (auto-generated)
  user_id: string
  portfolio_id: string
  holding_id: string | null  // FK to holdings (null if holding was since deleted)
  
  // Core transaction data (from SnapTrade Activities API)
  type: string               // "BUY" | "SELL" | "DIVIDEND" | "CONTRIBUTION" | "WITHDRAWAL" |
                              // "REI" (dividend reinvestment) | "STOCK_DIVIDEND" | "INTEREST" |
                              // "FEE" | "TAX" | "SPLIT" | "TRANSFER"
  ticker: string              // e.g., "AAPL"
  company_name: string | null
  
  // Financial details
  price: number | null        // price per unit at time of transaction
  units: number | null        // number of shares (positive for BUY, negative for SELL)
  amount: number | null       // total dollar amount (negative for BUY, positive for SELL)
  fee: number | null          // transaction fees
  currency: string            // "USD"
  
  // Dates
  trade_date: timestamp       // when the trade was executed
  settlement_date: timestamp | null  // when the trade settled
  
  // Tax-relevant fields
  cost_basis_impact: number | null   // how this transaction affects cost basis
  realized_gain_loss: number | null  // for SELL: (sell_price - cost_basis) * units
  holding_period: string | null      // "short_term" | "long_term" (for SELL transactions)
  wash_sale_flag: boolean | null     // true if a BUY within 30 days of a SELL at loss
  
  // Options-specific (future use)
  option_type: string | null  // "BUY_TO_OPEN" | "BUY_TO_CLOSE" | "SELL_TO_OPEN" | "SELL_TO_CLOSE"
  option_symbol: string | null
  
  // Metadata
  description: string | null  // human-readable description from broker
  external_reference_id: string | null  // broker's transaction ID for dedup
  fx_rate: number | null      // foreign exchange rate if applicable
  data_source: string         // "snaptrade" | "robin_stocks" | "csv_import" | "manual"
  raw_data: map | null        // original SnapTrade response for debugging
  
  created_at: timestamp
  updated_at: timestamp
}
```

#### `refresh_jobs` (tracks background refresh state)
```
{
  id: string (auto-generated)
  user_id: string
  portfolio_id: string | null (null = refresh all)
  status: string ("pending" | "running" | "completed" | "failed")
  progress: number (0-100)
  total_tickers: number
  processed_tickers: number
  errors: array [ { ticker: string, error: string } ]
  started_at: timestamp | null
  completed_at: timestamp | null
  created_at: timestamp
}
```

### 2.2 Pydantic Models (Backend)

Create these files:

- `backend/app/models/portfolio.py` — Portfolio, PortfolioCreate, PortfolioUpdate, PortfolioResponse
- `backend/app/models/holding.py` — Holding, HoldingCreate, HoldingUpdate, HoldingResponse, HoldingLot, HoldingImportRow
- `backend/app/models/stock_data.py` — StockData, StockMetrics, ValuationMetrics, AnalystInfo
- `backend/app/models/refresh_job.py` — RefreshJob, RefreshJobCreate, RefreshJobStatus
- `backend/app/models/broker_connection.py` — BrokerConnection, BrokerConnectionCreate, SupportedBroker, SyncResult
- `backend/app/models/transaction.py` — Transaction, TransactionCreate, TransactionResponse, TransactionType, TaxSummary

### 2.3 TypeScript Types (Frontend)

Add to `frontend/src/types/index.ts` or create `frontend/src/types/investments.ts`:

- `Portfolio`, `PortfolioCreate`
- `Holding`, `HoldingWithMetrics`
- `StockData`, `ValuationMetrics`
- `RefreshJob`, `RefreshStatus`
- `PortfolioSummary` (aggregated totals)
- `ImportResult` (CSV import response)
- `BrokerConnection`, `BrokerConnectionStatus` (NEW)
- `SupportedBroker`, `BrokerAuthMethod` (NEW)
- `DirectBrokerConnect` (NEW — for robin_stocks, pyetrade, schwab-py)
- `SyncResult` (NEW — result of broker sync)
- `Transaction`, `TransactionType` (NEW — buy/sell/dividend activity from SnapTrade)
- `TaxSummary`, `TaxLotDetail` (NEW — aggregated tax data per holding)
- `AutoRefreshConfig` (NEW — webhook + auto-sync settings)

---

## 3. API Endpoints

### 3.1 Portfolio Management

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/portfolios` | Create a new portfolio |
| `GET` | `/api/v1/portfolios` | List user's portfolios |
| `GET` | `/api/v1/portfolios/{id}` | Get portfolio with summary |
| `PUT` | `/api/v1/portfolios/{id}` | Update portfolio metadata |
| `DELETE` | `/api/v1/portfolios/{id}` | Delete portfolio and all holdings |

### 3.2 Broker Connections (Automatic Sync — Connect / Disconnect / Refresh / Reconnect)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/broker-connections` | List user's broker connections with status |
| `POST` | `/api/v1/broker-connections/snaptrade/init` | Initialize SnapTrade user + get connection portal URL |
| `GET` | `/api/v1/broker-connections/snaptrade/callback` | Handle SnapTrade OAuth redirect |
| `POST` | `/api/v1/broker-connections/snaptrade/reconnect/{id}` | Re-auth an expired/broken SnapTrade connection |
| `POST` | `/api/v1/broker-connections/direct` | Connect via direct broker API (robin_stocks, pyetrade, schwab-py) |
| `DELETE` | `/api/v1/broker-connections/{id}` | **Disconnect** — revoke broker access + cleanup tokens |
| `POST` | `/api/v1/broker-connections/{id}/sync` | **Refresh** — sync holdings + activities from connected broker |
| `POST` | `/api/v1/broker-connections/{id}/sync-activities` | Sync transaction history only (buy/sell/dividend) |
| `GET` | `/api/v1/broker-connections/{id}/accounts` | List accounts under a connection |
| `GET` | `/api/v1/broker-connections/supported-brokers` | List available brokers + connection methods |
| `PUT` | `/api/v1/broker-connections/{id}/auto-refresh` | Enable/disable auto-refresh (webhook-based sync) |
| `POST` | `/api/v1/broker-connections/webhook` | SnapTrade webhook receiver (push-based position updates) |

### 3.3 Holdings Management

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/portfolios/{id}/holdings` | Add a holding manually |
| `GET` | `/api/v1/portfolios/{id}/holdings` | List holdings with current metrics |
| `PUT` | `/api/v1/portfolios/{id}/holdings/{hid}` | Update holding (shares, cost basis) |
| `DELETE` | `/api/v1/portfolios/{id}/holdings/{hid}` | Remove a holding |
| `POST` | `/api/v1/portfolios/{id}/holdings/import` | Import holdings from CSV (fallback) |
| `POST` | `/api/v1/portfolios/{id}/holdings/{hid}/lots` | Add a purchase lot |
| `DELETE` | `/api/v1/portfolios/{id}/holdings/{hid}/lots/{lid}` | Remove a purchase lot |

### 3.4 Transaction History & Tax Data (NEW)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/portfolios/{id}/transactions` | List all transactions for a portfolio (filterable by type, ticker, date range) |
| `GET` | `/api/v1/portfolios/{id}/transactions/summary` | Aggregated transaction summary (total buys, sells, dividends, fees) |
| `GET` | `/api/v1/portfolios/{id}/holdings/{hid}/transactions` | Transactions for a specific holding |
| `GET` | `/api/v1/portfolios/{id}/holdings/{hid}/tax-lots` | Tax lot detail for a holding (purchase date, cost basis, LONG/SHORT) |
| `GET` | `/api/v1/portfolios/{id}/tax-summary` | Tax summary: realized gains/losses, short-term vs long-term, dividend income |
| `POST` | `/api/v1/portfolios/{id}/transactions` | Add a transaction manually (for manual portfolios) |

**Transaction query parameters:**
- `type` — filter by BUY, SELL, DIVIDEND, etc.
- `ticker` — filter by stock symbol
- `start_date` / `end_date` — date range filter
- `page` / `limit` — pagination (default 50 per page)

**Tax summary response includes:**
- Total realized gains/losses (year-to-date)
- Short-term vs long-term capital gains breakdown
- Total dividend income (qualified vs ordinary)
- Total fees paid
- Per-holding cost basis detail
- Wash sale warnings

### 3.5 Stock Data & Analysis

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/stocks/{ticker}` | Get cached stock data + fundamentals |
| `GET` | `/api/v1/stocks/{ticker}/history` | Get price history (for sparkline charts) |
| `GET` | `/api/v1/stocks/search?q={query}` | Search stocks by name or ticker |

### 3.6 Portfolio Analysis

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/api/v1/portfolios/{id}/analysis` | Full portfolio analysis |
| `GET` | `/api/v1/portfolios/{id}/analysis/allocation` | Sector/asset allocation |
| `GET` | `/api/v1/portfolios/{id}/analysis/performance` | CAGR, total return, time-weighted |
| `GET` | `/api/v1/portfolios/summary` | Cross-portfolio aggregated summary |

**Analysis response includes:**
- Total portfolio value, total cost basis, total gain/loss ($ and %)
- Per-stock: CAGR, total return %, annualized return
- Sector allocation pie data
- Top gainers / losers
- Overvalued / undervalued flags (based on P/E vs sector avg)
- Dividend income estimate (annual)

### 3.7 Background Refresh & Auto-Sync

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/api/v1/portfolios/{id}/refresh` | Trigger manual refresh for one portfolio |
| `POST` | `/api/v1/portfolios/refresh-all` | Trigger refresh for all user portfolios |
| `GET` | `/api/v1/refresh-jobs/{job_id}` | Poll refresh job status |
| `GET` | `/api/v1/refresh-jobs/latest` | Get latest refresh job for current user |
| `POST` | `/api/v1/refresh-jobs/auto-sync` | Trigger auto-sync for all connected brokers (called by webhook) |

---

## 4. Backend Services

### 4.1 New Service Files

```
backend/app/services/
├── portfolio_service.py           # Portfolio CRUD
├── holding_service.py             # Holding CRUD + CSV import
├── stock_data_service.py          # yfinance + EDGAR data fetching
├── portfolio_analysis_service.py  # Calculations (CAGR, P/E, etc.)
├── refresh_service.py             # Background job orchestration
├── transaction_service.py         # Transaction/activity CRUD + tax calculations
├── broker_sync/
│   ├── __init__.py
│   ├── base_provider.py           # Abstract broker provider interface
│   ├── snaptrade_provider.py      # SnapTrade unified API integration
│   ├── robinhood_provider.py      # robin_stocks direct API
│   ├── etrade_provider.py         # pyetrade direct API
│   ├── schwab_provider.py         # schwab-py direct API
│   ├── broker_sync_service.py     # Orchestrates sync across providers
│   └── connection_service.py      # Manages broker connection lifecycle
└── csv_parsers/
    ├── __init__.py
    ├── base_parser.py              # Abstract CSV parser
    ├── robinhood_parser.py         # Robinhood CSV format
    ├── etrade_parser.py            # E*Trade CSV format
    ├── fidelity_parser.py          # Fidelity CSV format
    └── generic_parser.py           # Generic/manual CSV
```

### 4.2 Broker Sync Service (NEW — `broker_sync/`)

This is the core new subsystem that pulls holdings data directly from brokerages.

#### 4.2.1 Abstract Provider Interface (`base_provider.py`)

```python
from abc import ABC, abstractmethod
from typing import Optional

class BrokerProvider(ABC):
    """Abstract interface all broker providers must implement."""
    
    @abstractmethod
    async def connect(self, user_id: str, credentials: dict) -> BrokerConnection:
        """Initiate connection to broker. Returns connection object."""
    
    @abstractmethod
    async def disconnect(self, connection: BrokerConnection) -> None:
        """Revoke access and clean up stored tokens."""
    
    @abstractmethod
    async def list_accounts(self, connection: BrokerConnection) -> list[BrokerAccount]:
        """List investment accounts under this connection."""
    
    @abstractmethod
    async def get_positions(self, connection: BrokerConnection, account_id: str) -> list[BrokerPosition]:
        """Fetch current positions/holdings from the broker."""
    
    @abstractmethod
    async def get_account_balances(self, connection: BrokerConnection, account_id: str) -> AccountBalance:
        """Fetch account balance info (cash, total value, etc.)."""
    
    @abstractmethod
    async def is_connected(self, connection: BrokerConnection) -> bool:
        """Check if the connection is still valid/active."""
    
    @abstractmethod
    async def get_activities(
        self, connection: BrokerConnection, account_id: str,
        start_date: date | None = None, end_date: date | None = None
    ) -> list[BrokerActivity]:
        """Fetch transaction history (buys, sells, dividends, fees, etc.)."""
    
    @abstractmethod
    async def get_tax_lots(self, connection: BrokerConnection, account_id: str) -> list[BrokerTaxLot]:
        """Fetch tax lot detail per position (if supported by broker)."""
    
    @abstractmethod
    async def disconnect(self, connection: BrokerConnection) -> None:
        """Revoke access, clean up stored tokens, deregister webhooks."""
    
    @abstractmethod
    async def reconnect(self, connection: BrokerConnection) -> str | None:
        """Re-authenticate an expired connection. Returns redirect_url if OAuth needed."""

# Normalized position returned by all providers:
@dataclass
class BrokerPosition:
    ticker: str
    company_name: str
    shares: float
    average_cost_basis: float  # per share
    current_price: float
    current_value: float
    asset_type: str  # "stock", "etf", "mutual_fund", "crypto", "option"
    currency: str
    # Optional (not all providers return these)
    lots: list[dict] | None = None  # [{date, shares, price}]
    unrealized_gain: float | None = None
    day_change_pct: float | None = None

# Normalized activity/transaction returned by all providers:
@dataclass
class BrokerActivity:
    type: str               # "BUY" | "SELL" | "DIVIDEND" | "FEE" | "TAX" | "SPLIT" | etc.
    ticker: str
    price: float | None     # price per unit
    units: float | None     # number of shares
    amount: float | None    # total dollar amount
    fee: float | None       # transaction fee
    trade_date: datetime
    settlement_date: datetime | None
    currency: str
    description: str | None
    external_reference_id: str | None  # broker's tx ID for deduplication
    option_type: str | None  # BUY_TO_OPEN, SELL_TO_CLOSE, etc.
    raw_data: dict | None    # original response for audit

# Normalized tax lot returned by providers that support it:
@dataclass
class BrokerTaxLot:
    ticker: str
    original_purchase_date: date
    quantity: float
    purchased_price: float   # per share
    cost_basis: float        # total cost basis for this lot
    current_value: float | None
    position_type: str       # "LONG" or "SHORT"
```

#### 4.2.2 SnapTrade Provider (`snaptrade_provider.py`) — PRIMARY

```python
# SnapTrade is the recommended primary provider because:
# - Single integration covers Robinhood, Fidelity, E*Trade, Schwab, Webull,
#   Interactive Brokers, Chase, and 20+ more
# - OAuth-based: user connects via SnapTrade's portal, no credentials stored
# - Free tier: 5 concurrent brokerage connections (plenty for personal/family)
# - SOC 2 Type 2 compliant
# - Official Python SDK: snaptrade-python-sdk

from snaptrade_client import SnapTrade

class SnapTradeProvider(BrokerProvider):
    def __init__(self):
        self.client = SnapTrade(
            consumer_key=settings.snaptrade_consumer_key,
            client_id=settings.snaptrade_client_id,
        )
    
    async def connect(self, user_id: str, credentials: dict) -> BrokerConnection:
        """
        Flow:
        1. Register a SnapTrade user (one-time per app user)
           client.authentication.register_snap_trade_user(user_id=user_id)
           → returns { userId, userSecret }
        2. Generate connection portal URL
           client.authentication.login_snap_trade_user(
               user_id=user_id, user_secret=user_secret
           )
           → returns { redirectURI: "https://app.snaptrade.com/..." }
        3. User opens redirectURI, logs into their broker via OAuth
        4. SnapTrade redirects back to our callback URL
        5. We now have access to the user's brokerage data
        """
    
    async def get_positions(self, connection, account_id):
        """
        response = client.account_information.get_user_account_positions(
            user_id=connection.snaptrade_user_id,
            user_secret=connection.snaptrade_user_secret,
            account_id=account_id,
        )
        # Normalize SnapTrade positions to BrokerPosition format
        """
    
    async def get_activities(self, connection, account_id, start_date=None, end_date=None):
        """
        response = client.transactions_and_reporting.get_activities(
            user_id=connection.snaptrade_user_id,
            user_secret=connection.snaptrade_user_secret,
            account_id=account_id,
            start_date=start_date,  # ISO 8601
            end_date=end_date,
        )
        # Returns list of UniversalActivity with:
        #   type: BUY | SELL | DIVIDEND | CONTRIBUTION | WITHDRAWAL |
        #         REI (dividend reinvest) | STOCK_DIVIDEND | INTEREST |
        #         FEE | TAX | SPLIT | TRANSFER
        #   price, units, amount, fee, trade_date, settlement_date,
        #   symbol, option_type, description, external_reference_id
        # Normalize to BrokerActivity format
        """
    
    async def get_tax_lots(self, connection, account_id):
        """
        Tax lots are included in the Position model (disabled by default).
        Contact SnapTrade support to enable tax_lots on positions.
        
        Each position.tax_lots contains:
        - original_purchase_date: date of purchase
        - quantity: shares in this lot
        - purchased_price: price per share for this lot
        - cost_basis: total cost basis of the lot
        - current_value: current market value
        - position_type: "LONG" or "SHORT"
        
        Normalize to BrokerTaxLot format.
        """
    
    async def disconnect(self, connection):
        """
        Full disconnect lifecycle:
        1. Revoke the SnapTrade authorization:
           client.connections.remove_brokerage_authorization(
               authorization_id=connection.snaptrade_authorization_id,
               user_id=connection.snaptrade_user_id,
               user_secret=connection.snaptrade_user_secret,
           )
        2. Update broker_connection status to "disconnected"
        3. Set disconnected_at timestamp
        4. Do NOT delete the SnapTrade user (they may reconnect)
        5. Do NOT delete transaction history (needed for tax records)
        6. Mark all associated portfolios sync_status to "disconnected"
        """
    
    async def reconnect(self, connection):
        """
        Re-auth flow for expired/broken connections:
        1. Generate new connection portal URL with existing SnapTrade user:
           client.authentication.login_snap_trade_user(
               user_id=connection.snaptrade_user_id,
               user_secret=connection.snaptrade_user_secret,
               broker=connection.broker,  # pre-select the same broker
               reconnect=connection.snaptrade_authorization_id,
           )
        2. Return { redirect_url } to frontend
        3. User re-authenticates via broker OAuth
        4. On callback: update authorization_id, set status to "active"
        5. Trigger a full sync
        """
    
    async def sync_all_holdings(self, connection) -> list[BrokerPosition]:
        """
        1. List all accounts under this connection
        2. For each account, get positions (includes average_purchase_price)
        3. Merge positions across accounts (same ticker → combine shares)
        4. Return normalized list
        """
    
    async def sync_all_activities(self, connection, since: date = None) -> list[BrokerActivity]:
        """
        Sync transaction history:
        1. List all accounts under this connection
        2. For each account, get activities since last sync (or all time if first sync)
        3. Deduplicate using external_reference_id
        4. Return normalized list
        """
    
    async def register_webhook(self, connection) -> None:
        """
        Register SnapTrade webhook for push-based updates:
        - Event: ACCOUNT_HOLDINGS_UPDATED
        - URL: https://api.blueelephants.org/api/v1/broker-connections/webhook
        - When SnapTrade detects position changes, it sends a POST to our webhook
        - We then trigger an auto-sync for the affected connection
        """

# SnapTrade connection lifecycle:
# 1. INIT: POST /broker-connections/snaptrade/init
#    → Register SnapTrade user (if first time)
#    → Generate portal URL with our callback_url
#    → Return { redirect_url } to frontend
#
# 2. CONNECT: Frontend opens redirect_url (popup or redirect)
#    → User logs into broker via SnapTrade's OAuth portal
#    → SnapTrade redirects to our callback: GET /broker-connections/snaptrade/callback
#
# 3. CALLBACK: GET /broker-connections/snaptrade/callback?...
#    → Extract connection details from SnapTrade
#    → Store broker_connection in Firestore
#    → Auto-create portfolio for each account
#    → Trigger initial sync
#
# 4. SYNC: POST /broker-connections/{id}/sync
#    → Pull latest positions from SnapTrade API
#    → Update holdings in Firestore
#    → Fetch market data for new tickers
```

#### 4.2.3 Direct Broker Providers (Alternative)

These are opt-in alternatives for users who prefer direct API access.

**Robinhood (`robinhood_provider.py`)**
```python
import robin_stocks.robinhood as rh

class RobinhoodProvider(BrokerProvider):
    """
    Uses robin_stocks library (unofficial Robinhood API wrapper).
    
    Auth: Username + password + MFA (TOTP)
    IMPORTANT: User provides Robinhood credentials which are used
    to get a session token. We do NOT store the password — only 
    the session token (which expires and needs re-auth).
    
    Capabilities:
    - rh.login(username, password, mfa_code=mfa)
    - rh.build_holdings()  → dict of all positions with cost basis
    - rh.get_open_stock_positions()
    - rh.get_dividends()
    
    Limitations:
    - Unofficial API — can break without notice
    - Requires 2FA setup (TOTP recommended)
    - Session tokens expire; may need periodic re-auth
    """
```

**E*Trade (`etrade_provider.py`)**
```python
import pyetrade

class ETradeProvider(BrokerProvider):
    """
    Uses pyetrade library (wraps E*Trade's official API).
    
    Auth: OAuth 1.0a — user gets API key from E*Trade developer portal
    (https://developer.etrade.com). Free for personal use.
    
    Capabilities:
    - accounts.list_accounts()
    - accounts.get_account_portfolio(account_id_key)
    - accounts.get_portfolio_position_lot(account_id_key, position_id)
    - market.get_quote([symbols])
    
    Setup steps for user:
    1. Go to https://developer.etrade.com
    2. Create an app → get consumer_key + consumer_secret  
    3. Enter keys in our Settings page
    4. Complete OAuth verification flow
    """
```

**Schwab (`schwab_provider.py`)**
```python
from schwab import auth, client

class SchwabProvider(BrokerProvider):
    """
    Uses schwab-py library (wraps Schwab's official Consumer API).
    
    Auth: OAuth 2.0 — user registers app at https://developer.schwab.com
    Free for personal use. App must be approved (takes a few days).
    
    Capabilities:
    - client.get_accounts()  → all accounts with positions
    - client.get_account(account_hash, fields=['positions'])
    - client.get_quotes([symbols])
    - client.get_price_history(symbol)
    
    Setup steps for user:
    1. Go to https://developer.schwab.com
    2. Create an app → get api_key + app_secret + callback_url
    3. Wait for approval
    4. Enter keys in our Settings page
    5. Complete OAuth flow (browser-based token generation)
    """
```

#### 4.2.4 Broker Sync Service (`broker_sync_service.py`)

```python
class BrokerSyncService:
    """
    Orchestrates the sync process across all provider types.
    
    Key responsibilities:
    1. Determine which provider to use based on connection type
    2. Pull positions from broker
    3. Normalize to common format (BrokerPosition)
    4. Diff against existing holdings in Firestore
    5. Apply changes: add new, update changed, optionally remove sold
    6. Trigger market data refresh for any new tickers
    """
    
    async def sync_portfolio(self, portfolio_id: str, user_id: str) -> SyncResult:
        """
        Full sync flow:
        1. Load portfolio + its broker_connection
        2. Get provider instance based on connection.provider
        3. Fetch positions from broker
        4. For each position:
           a. If ticker exists in holdings → update shares, cost basis
           b. If ticker is new → create new holding
           c. If existing holding not in broker positions → mark as "sold" or flag
        5. Return SyncResult with counts (added, updated, removed, errors)
        """
    
    async def diff_positions(
        self, 
        broker_positions: list[BrokerPosition], 
        existing_holdings: list[Holding]
    ) -> PositionDiff:
        """
        Returns:
        - to_add: positions in broker but not in our DB
        - to_update: positions that changed (shares or cost basis differ)
        - to_remove: positions in our DB but not in broker (user sold)
        - unchanged: positions that match
        """

@dataclass
class SyncResult:
    added: int
    updated: int
    removed: int
    errors: list[dict]  # [{ticker, error}]
    synced_at: datetime
    activities_synced: int  # number of new transactions stored
    tax_lots_synced: int    # number of tax lots updated

    async def sync_activities(
        self, portfolio_id: str, user_id: str, since: date = None
    ) -> int:
        """
        Sync transaction history:
        1. Load portfolio + broker_connection
        2. Fetch activities from broker (since last sync or all time)
        3. Deduplicate against existing transactions (by external_reference_id)
        4. Store new transactions in Firestore `transactions` collection
        5. Update holding cost basis if needed (from BUY/SELL activities)
        6. Update broker_connection.last_activities_synced_at
        7. Return count of new transactions stored
        """
    
    async def sync_tax_lots(self, portfolio_id: str, user_id: str) -> int:
        """
        Sync tax lot data:
        1. Load portfolio + broker_connection
        2. Fetch positions with tax_lots from SnapTrade
        3. For each holding, update lots array with SnapTrade tax lot data
        4. Calculate holding_period ("short_term" / "long_term" / "mixed")
        5. Return count of lots updated
        """
```

### 4.3 Stock Data Service (`stock_data_service.py`)

```python
# Key responsibilities:
# 1. Fetch current price + fundamentals from yfinance
# 2. Cache in Firestore `stock_data` collection (TTL: 15 min for price, 24h for fundamentals)
# 3. Batch-fetch multiple tickers efficiently
# 4. Fallback: if yfinance fails, try SEC EDGAR for fundamentals
# 5. Rate-limit: max 5 concurrent requests to avoid throttling

# Key functions:
async def get_stock_data(ticker: str, force_refresh: bool = False) -> StockData
async def get_batch_stock_data(tickers: list[str]) -> dict[str, StockData]
async def search_stocks(query: str) -> list[StockSearchResult]
async def get_price_history(ticker: str, period: str = "1y") -> list[PricePoint]
```

**yfinance usage pattern:**
```python
import yfinance as yf

ticker = yf.Ticker("AAPL")
info = ticker.info  # All fundamentals
history = ticker.history(period="1y")  # Price history

# Extract metrics:
# info["trailingPE"]       -> P/E ratio
# info["forwardPE"]        -> Forward P/E  
# info["priceToSalesTrailing12Months"] -> P/S
# info["priceToBook"]      -> P/B
# info["pegRatio"]         -> PEG
# info["profitMargins"]    -> Profit margin
# info["dividendYield"]    -> Dividend yield
# info["debtToEquity"]     -> D/E ratio
# info["returnOnEquity"]   -> ROE
# info["revenueGrowth"]    -> Revenue growth YoY
# info["earningsGrowth"]   -> Earnings growth YoY
# info["currentPrice"]     -> Current price
# info["targetMeanPrice"]  -> Analyst target price
# info["recommendationKey"] -> Analyst recommendation
```

### 4.4 Portfolio Analysis Service (`portfolio_analysis_service.py`)

```python
# Key calculations:

def calculate_total_gain(holding) -> tuple[float, float]:
    """Returns (gain_dollars, gain_percent)"""
    gain = (current_price - avg_cost) * shares
    gain_pct = ((current_price - avg_cost) / avg_cost) * 100
    return gain, gain_pct

def calculate_cagr(holding) -> float:
    """
    CAGR = (Current Value / Total Cost)^(1/years) - 1
    Uses first_purchase_date from lots or holding.
    If held < 1 year, return simple annualized return.
    Edge case: if cost basis is 0 (gifted stock), return None.
    """

def calculate_portfolio_metrics(holdings, stock_data_map) -> PortfolioAnalysis:
    """
    Aggregated metrics:
    - Total value, total cost, total gain/loss
    - Weighted average P/E, P/S across portfolio
    - Sector allocation percentages
    - Top 5 gainers, top 5 losers
    - Estimated annual dividend income
    - Portfolio beta (weighted avg of individual betas)
    """

def calculate_sector_allocation(holdings, stock_data_map) -> list[SectorAllocation]:
    """Sector breakdown by market value weight"""

def calculate_risk_metrics(holdings, stock_data_map) -> RiskMetrics:
    """
    - Concentration risk (any single stock > 20% of portfolio)
    - Sector concentration (any sector > 40%)
    - High P/E warnings (stocks with P/E > 40)
    - Missing dividend coverage
    """
```

### 4.5 CSV Import Parsers (Fallback)

Each broker exports CSVs in different formats. The parsers normalize to a common `HoldingImportRow`:

```python
@dataclass
class HoldingImportRow:
    ticker: str
    company_name: str
    shares: float
    average_cost: float  # per share
    asset_type: str  # stock, etf, etc.
```

**Robinhood CSV columns**: `Instrument, Name, Quantity, Average Cost, Equity, ...`
**E*Trade CSV columns**: `Symbol, Description, Quantity, Price Paid, ...`  
**Fidelity CSV columns**: `Symbol, Description, Quantity, Cost Basis Per Share, ...`

The import endpoint should:
1. Parse CSV with the appropriate parser based on `broker` field
2. Validate tickers exist (quick yfinance lookup)
3. Merge with existing holdings (same ticker → update shares + recalculate avg cost)
4. Return a summary: imported count, skipped, errors

### 4.6 Background Refresh Service (`refresh_service.py`)

```python
# Flow (Manual Refresh — user clicks "Refresh"):
# 1. User clicks "Refresh" → POST /portfolios/{id}/refresh
# 2. Create a RefreshJob document (status=pending)
# 3. Return job_id immediately (202 Accepted)
# 4. Spawn asyncio.create_task() to run refresh in background
# 5. Background task:
#    a. Set job status to "running"
#    b. **If portfolio has broker_connection → sync from broker:**
#       - Pull latest positions via SnapTrade/direct API
#       - Diff and update holdings in Firestore
#       - Pull new activities/transactions since last sync
#       - Store new transactions in Firestore `transactions` collection
#       - Sync tax lots if available (SnapTrade)
#    c. Collect all unique tickers from user's holdings
#    d. Batch-fetch stock data (yfinance) — max 5 concurrent
#    e. Update stock_data cache in Firestore
#    f. Update each holding's current_price, current_value, gain/loss
#    g. Update portfolio's last_synced_at
#    h. Set job status to "completed" or "failed"
# 6. Frontend polls GET /refresh-jobs/{job_id} every 2-3 seconds
# 7. Once completed, frontend refetches portfolio data
#
# Flow (Auto-Refresh — SnapTrade webhook):
# 1. SnapTrade detects position changes at the brokerage
# 2. SnapTrade sends POST to /api/v1/broker-connections/webhook
#    with event type ACCOUNT_HOLDINGS_UPDATED + account identifiers
# 3. Backend validates the webhook signature
# 4. Backend identifies the broker_connection + portfolio(s)
# 5. If auto_refresh_enabled is true:
#    a. Spawn background sync task (same as manual steps 5b-5h)
#    b. No RefreshJob created — this is a silent background update
# 6. Frontend shows "Updated X min ago" badge — no user action needed

# Edge cases:
# - If a refresh is already running for this portfolio, return 409 Conflict
# - If yfinance rate-limits, implement exponential backoff (3 retries)
# - If a ticker is delisted, mark holding with warning flag
# - Timeout: if job runs > 5 minutes, mark as failed
# - Cloud Run max request timeout is 3600s, but background tasks survive
#   the request lifecycle only if using asyncio properly
```

**Important Cloud Run consideration:** Since Cloud Run may terminate instances, for production you should consider:
- Using Cloud Tasks to trigger a separate refresh endpoint
- Or using a Cloud Run Job for long-running refreshes
- For MVP, `asyncio.create_task()` works if refreshes complete within the instance lifecycle

---

## 5. Frontend Implementation

### 5.1 New Pages & Components

```
frontend/src/
├── pages/
│   ├── Investments.tsx          # Main investments page (portfolio list + summary)
│   └── PortfolioDetail.tsx      # Single portfolio detail with holdings table
├── components/
│   └── Investments/
│       ├── PortfolioCard.tsx     # Portfolio summary card
│       ├── PortfolioForm.tsx     # Create/edit portfolio modal
│       ├── ConnectBrokerModal.tsx   # NEW: Broker connection flow (SnapTrade popup + direct API forms)
│       ├── BrokerConnectionCard.tsx # NEW: Shows connection status, last sync, reconnect button
│       ├── HoldingsTable.tsx     # Main holdings data table
│       ├── HoldingRow.tsx        # Single row in holdings table
│       ├── HoldingForm.tsx       # Add/edit holding modal
│       ├── CSVImportModal.tsx    # CSV upload + preview + import (fallback)
│       ├── StockSearchInput.tsx  # Autocomplete stock search
│       ├── RefreshButton.tsx     # Refresh button with spinner + status
│       ├── SyncStatusBadge.tsx   # NEW: Shows broker sync status (connected/disconnected/error)
│       ├── TransactionHistory.tsx # NEW: Transaction list with filters (buy/sell/dividend/all)
│       ├── TaxLotViewer.tsx      # NEW: Per-holding tax lot detail (purchase date, cost basis, LONG/SHORT)
│       ├── DisconnectBrokerModal.tsx # NEW: Confirm disconnect with data retention info
│       ├── AutoRefreshToggle.tsx  # NEW: Toggle auto-sync on/off per connection
│       ├── PortfolioSummaryBar.tsx  # Total value, gain/loss, day change
│       ├── SectorAllocationChart.tsx # Pie chart for sector breakdown
│       ├── AnalysisPanel.tsx     # Expanded metrics panel
│       └── StockDetailDrawer.tsx # Slide-out drawer with full stock data
```

### 5.2 Holdings Table Columns

The main holdings table should display these columns (sortable):

| Column | Description | Format |
|--------|-------------|--------|
| Ticker | Stock symbol | Bold, linked to detail |
| Company | Company name | Truncated |
| Shares | Number of shares | 2 decimal |
| Avg Cost | Average cost basis/share | $XX.XX |
| Current Price | Live price | $XX.XX |
| Day Change | Today's change | +$X.XX (+X.XX%) with green/red |
| Total Value | Current market value | $XX,XXX.XX |
| Total Gain/Loss | Unrealized gain/loss | +$X,XXX (+XX.X%) green/red |
| CAGR | Compound annual growth rate | XX.X% |
| P/E | Trailing P/E ratio | XX.X or "N/A" |
| Fwd P/E | Forward P/E ratio | XX.X or "N/A" |
| P/S | Price/Sales ratio | XX.X or "N/A" |
| Div Yield | Dividend yield | X.XX% or "—" |
| Sector | Company sector | Badge |
| Actions | Edit / Delete buttons | Icons |

**Additional expandable row data** (click to expand):
- P/B, PEG, EV/EBITDA
- Profit margin, ROE, ROA
- Revenue growth, earnings growth
- Analyst target price + recommendation
- Debt/equity, current ratio
- Individual purchase lots

### 5.3 Portfolio Summary Bar (top of page)

```
┌──────────────────────────────────────────────────────────────┐
│  Total Value        Total Cost      Total Gain/Loss   Day Δ │
│  $145,230.50       $112,500.00     +$32,730.50       +$450  │
│                                     (+29.1%)         (+0.3%)│
│                                                             │
│  Positions: 15    Last Refreshed: 5 min ago   [🔄 Refresh]  │
└──────────────────────────────────────────────────────────────┘
```

### 5.4 Routing

Add to `App.tsx`:
```tsx
<Route path="investments" element={<Investments />} />
<Route path="investments/:portfolioId" element={<PortfolioDetail />} />
```

Add "Investments" to the sidebar navigation in `Layout.tsx`.

### 5.5 API Service Layer

Create `frontend/src/services/investmentApi.ts`:

```typescript
export const brokerConnectionApi = {
  list: () => api.get('/broker-connections'),
  initSnapTrade: (broker?: string) => api.post('/broker-connections/snaptrade/init', { broker }),
  connectDirect: (data: DirectBrokerConnect) => api.post('/broker-connections/direct', data),
  disconnect: (connectionId: string) => api.delete(`/broker-connections/${connectionId}`),
  reconnect: (connectionId: string) => api.post(`/broker-connections/snaptrade/reconnect/${connectionId}`),
  sync: (connectionId: string) => api.post(`/broker-connections/${connectionId}/sync`),
  syncActivities: (connectionId: string) => api.post(`/broker-connections/${connectionId}/sync-activities`),
  listAccounts: (connectionId: string) => api.get(`/broker-connections/${connectionId}/accounts`),
  getSupportedBrokers: () => api.get('/broker-connections/supported-brokers'),
  updateAutoRefresh: (connectionId: string, enabled: boolean) =>
    api.put(`/broker-connections/${connectionId}/auto-refresh`, { enabled }),
}

export const transactionApi = {
  list: (portfolioId: string, params?: { type?: string; ticker?: string; start_date?: string; end_date?: string; page?: number; limit?: number }) =>
    api.get(`/portfolios/${portfolioId}/transactions`, { params }),
  summary: (portfolioId: string) => api.get(`/portfolios/${portfolioId}/transactions/summary`),
  forHolding: (portfolioId: string, holdingId: string) =>
    api.get(`/portfolios/${portfolioId}/holdings/${holdingId}/transactions`),
  taxLots: (portfolioId: string, holdingId: string) =>
    api.get(`/portfolios/${portfolioId}/holdings/${holdingId}/tax-lots`),
  taxSummary: (portfolioId: string) => api.get(`/portfolios/${portfolioId}/tax-summary`),
  create: (portfolioId: string, data: TransactionCreate) =>
    api.post(`/portfolios/${portfolioId}/transactions`, data),
}

export const portfolioApi = {
  list: () => api.get('/portfolios'),
  get: (id: string) => api.get(`/portfolios/${id}`),
  create: (data: PortfolioCreate) => api.post('/portfolios', data),
  update: (id: string, data: PortfolioUpdate) => api.put(`/portfolios/${id}`, data),
  delete: (id: string) => api.delete(`/portfolios/${id}`),
  getAnalysis: (id: string) => api.get(`/portfolios/${id}/analysis`),
  getSummary: () => api.get('/portfolios/summary'),
}

export const holdingsApi = {
  list: (portfolioId: string) => api.get(`/portfolios/${portfolioId}/holdings`),
  create: (portfolioId: string, data: HoldingCreate) => api.post(`/portfolios/${portfolioId}/holdings`, data),
  update: (portfolioId: string, holdingId: string, data: HoldingUpdate) => api.put(`/portfolios/${portfolioId}/holdings/${holdingId}`, data),
  delete: (portfolioId: string, holdingId: string) => api.delete(`/portfolios/${portfolioId}/holdings/${holdingId}`),
  importCSV: (portfolioId: string, file: File, broker: string) => {
    const formData = new FormData()
    formData.append('file', file)
    formData.append('broker', broker)
    return api.post(`/portfolios/${portfolioId}/holdings/import`, formData, {
      headers: { 'Content-Type': 'multipart/form-data' }
    })
  },
}

export const stockApi = {
  get: (ticker: string) => api.get(`/stocks/${ticker}`),
  search: (query: string) => api.get(`/stocks/search`, { params: { q: query } }),
  history: (ticker: string, period?: string) => api.get(`/stocks/${ticker}/history`, { params: { period } }),
}

export const refreshApi = {
  triggerRefresh: (portfolioId: string) => api.post(`/portfolios/${portfolioId}/refresh`),
  triggerRefreshAll: () => api.post('/portfolios/refresh-all'),
  getJobStatus: (jobId: string) => api.get(`/refresh-jobs/${jobId}`),
  getLatestJob: () => api.get('/refresh-jobs/latest'),
}
```

### 5.6 State Management

Use `@tanstack/react-query` (already installed) for server state:

```typescript
// Example query keys:
['portfolios']                        // list
['portfolios', id]                    // single
['portfolios', id, 'holdings']        // holdings
['portfolios', id, 'analysis']        // analysis
['portfolios', id, 'transactions']    // transaction history
['portfolios', id, 'tax-summary']     // tax data
['broker-connections']                // broker connection list
['stocks', ticker]                    // stock data
['refresh-jobs', jobId]               // job polling

// Refresh polling with react-query:
useQuery({
  queryKey: ['refresh-jobs', jobId],
  queryFn: () => refreshApi.getJobStatus(jobId),
  refetchInterval: (data) => data?.status === 'completed' || data?.status === 'failed' ? false : 3000,
  enabled: !!jobId,
})
```

---

## 6. Broker Connection & Sync Flow (Detailed)

### 6.0 Connection Methods — User Flow

When a user creates a portfolio, they choose how to populate it:

```
┌──────────────────────────────────────────────────────────────┐
│              How do you want to add your holdings?           │
│                                                              │
│  ┌──────────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ 🔗 Connect       │  │ 📤 Import    │  │ ✏️ Manual     │  │
│  │    Brokerage     │  │    CSV File  │  │    Entry      │  │
│  │                  │  │              │  │               │  │
│  │ Auto-sync your   │  │ Upload a CSV │  │ Add stocks    │  │
│  │ positions from   │  │ export from  │  │ one by one    │  │
│  │ Robinhood,       │  │ your broker  │  │               │  │
│  │ Fidelity, etc.   │  │              │  │               │  │
│  │                  │  │              │  │               │  │
│  │ [Recommended]    │  │              │  │               │  │
│  └──────────────────┘  └──────────────┘  └───────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

### 6.0.1 SnapTrade Connection Flow (Primary — Recommended)

1. User clicks "Connect Brokerage" → selects broker from list
2. Backend calls `POST /broker-connections/snaptrade/init`:
   - If user has no SnapTrade user → register one (one-time)
   - Generate connection portal URL with callback to our app
   - Return `{ redirect_url }` to frontend
3. Frontend opens SnapTrade portal in popup/redirect:
   - User sees SnapTrade's broker selection (pre-filtered to chosen broker)
   - User logs into their broker via OAuth on the broker's site
   - **No credentials pass through our app**
4. SnapTrade redirects to our callback URL:
   `GET /broker-connections/snaptrade/callback?authorization=...`
5. Backend processes callback:
   - Fetch account list from SnapTrade
   - Create `broker_connection` document in Firestore
   - Auto-create one `portfolio` per brokerage account
   - Trigger initial holdings sync
6. Frontend redirects user to their new portfolio(s)

**SnapTrade Free Tier Limits:**
- 5 concurrent brokerage connections (e.g., 1 Robinhood + 1 Fidelity + 1 Schwab = 3 of 5)
- Unlimited API requests
- Real-time data (positions, orders, balances)
- Show a counter in the UI: "3 of 5 free connections used"

### 6.0.2 SnapTrade Disconnect Flow

When user clicks "Disconnect" on a broker connection:

1. Show `DisconnectBrokerModal` with info:
   - "Your transaction history and tax records will be preserved"
   - "You can reconnect anytime"
   - "Holdings will no longer auto-sync"
2. User confirms → `DELETE /broker-connections/{id}`
3. Backend:
   a. Revoke SnapTrade authorization via API
   b. Set `broker_connection.status` to `"disconnected"`
   c. Set `broker_connection.disconnected_at` to now
   d. Clear `snaptrade_user_secret` (encrypted token no longer valid)
   e. Update associated portfolios: `sync_status = "disconnected"`, `data_source = "manual"`
   f. **Do NOT delete**: portfolios, holdings, transactions (needed for tax records)
   g. **Do NOT delete**: the SnapTrade user (reusable for reconnect)
4. Frontend shows portfolio as "Disconnected — manual mode" with reconnect button

### 6.0.3 SnapTrade Reconnect Flow

When a connection is `disconnected` or `requires_reauth`:

1. User clicks "Reconnect" button on the portfolio card
2. `POST /broker-connections/snaptrade/reconnect/{id}`
3. Backend:
   a. Generate new portal URL with `reconnect=authorization_id` (pre-fills the same broker)
   b. Return `{ redirect_url }` to frontend
4. User re-authenticates via broker OAuth (same flow as initial connect)
5. On callback:
   a. Update authorization, set `status = "active"`, clear errors
   b. Set `last_reauth_at` and `connected_at`
   c. Re-enable `auto_refresh_enabled`
   d. Trigger full sync (positions + activities since disconnect)
6. Frontend shows portfolio as connected again

### 6.0.4 Auto-Refresh Model (SnapTrade Webhooks)

SnapTrade supports push-based updates via webhooks:

```
┌──────────────┐     positions change     ┌──────────────┐
│  Brokerage   │ ───────────────────────→ │  SnapTrade   │
│  (Robinhood, │                          │  Platform    │
│   Fidelity)  │                          │              │
└──────────────┘                          └──────┬───────┘
                                                  │ webhook POST
                                                  │ ACCOUNT_HOLDINGS_UPDATED
                                                  ▼
                                          ┌──────────────┐
                                          │  Our Backend  │
                                          │  /webhook     │
                                          └──────┬───────┘
                                                  │ background task
                                                  │ sync positions + activities
                                                  ▼
                                          ┌──────────────┐
                                          │  Firestore    │
                                          │  (holdings,   │
                                          │   transactions│
                                          └──────────────┘
```

**Webhook setup:**
1. On successful broker connection, call `register_webhook()` on the SnapTrade provider
2. SnapTrade sends `POST /api/v1/broker-connections/webhook` with:
   - `event_type`: `ACCOUNT_HOLDINGS_UPDATED`
   - `user_id`: SnapTrade user ID
   - `account_id`: affected account
3. Backend validates webhook signature (shared secret)
4. If `auto_refresh_enabled` is true for this connection:
   - Spawn background sync (positions + activities)
   - Update holdings + store new transactions silently
5. If `auto_refresh_enabled` is false: ignore the webhook (user opted out)

**Auto-refresh toggle:**
- User can enable/disable auto-refresh per connection in Settings
- `PUT /broker-connections/{id}/auto-refresh { enabled: true/false }`
- Default: enabled for new connections
- Disabling deregisters the webhook (saves unnecessary API calls)

### 6.0.5 Direct Broker API Flow (Alternative)

**For users who prefer direct access or have hit SnapTrade's free limit:**

1. User clicks "Connect Brokerage" → selects broker → "Use Direct API"
2. UI shows broker-specific setup instructions:

   **Robinhood (robin_stocks):**
   - Enter Robinhood username + password
   - Enter TOTP code from authenticator app
   - We authenticate, get session token, discard password
   - Session token stored encrypted in Firestore
   - ⚠️ Warn: "Unofficial API — may stop working if Robinhood changes their API"

   **E*Trade (pyetrade):**
   - User must first get API keys from https://developer.etrade.com (free)
   - Enter consumer_key + consumer_secret
   - Complete OAuth verification (browser redirect)
   - Tokens stored encrypted in Firestore

   **Schwab (schwab-py):**
   - User must register app at https://developer.schwab.com (free, 2-3 day approval)
   - Enter api_key + app_secret
   - Complete OAuth flow (browser-based)
   - Tokens stored encrypted + auto-refreshed

3. Backend validates credentials, creates `broker_connection`
4. Auto-create portfolio(s) and trigger initial sync

### 6.0.6 Sync Behavior

- **Manual refresh**: User clicks "Refresh" → syncs holdings + activities from broker + updates market data
- **Auto-refresh**: SnapTrade webhook triggers background sync when positions change at the brokerage
- **Activities sync**: On every refresh, pull new transactions since `last_activities_synced_at`
- **Data freshness**: Show "Last synced: X minutes ago" badge on each portfolio
- **Conflict handling**: If user manually edited a holding that also exists in broker, broker data wins on sync (with option to keep manual override)
- **Sold positions**: If a position disappears from broker, mark as "Sold" instead of deleting (preserves history + transactions)
- **Disconnected portfolios**: Continue showing last-known data, allow manual edits, no auto-sync
- **Transaction deduplication**: Use `external_reference_id` from SnapTrade to prevent duplicate transaction records

### 6.0.7 Config — New Environment Variables

```env
# SnapTrade (Primary broker sync)
SNAPTRADE_CLIENT_ID=your-snaptrade-client-id
SNAPTRADE_CONSUMER_KEY=your-snaptrade-consumer-key
SNAPTRADE_REDIRECT_URI=http://localhost:5173/investments/broker-callback
SNAPTRADE_WEBHOOK_SECRET=your-webhook-signing-secret  # for validating incoming webhooks

# Encryption key for storing broker API tokens
BROKER_TOKEN_ENCRYPTION_KEY=your-fernet-key-here

# Optional: Direct broker API defaults (users provide their own keys)
# These are NOT needed at the app level — each user provides their own
```

---

## 6.5 CSV Import Flow (Fallback — Detailed)

### 6.5.1 User Flow
1. User navigates to portfolio → clicks "Import Holdings" (or "Import CSV" if broker not supported)
2. Modal opens: select broker format (Robinhood / E*Trade / Fidelity / Generic)
3. User uploads CSV file
4. Frontend sends file to backend
5. Backend parses CSV, validates tickers, returns preview:
   ```json
   {
     "preview": [
       { "ticker": "AAPL", "name": "Apple Inc", "shares": 10, "avg_cost": 150.00, "status": "valid" },
       { "ticker": "INVALID", "name": "", "shares": 5, "avg_cost": 0, "status": "invalid_ticker" }
     ],
     "valid_count": 14,
     "invalid_count": 1,
     "duplicate_count": 2
   }
   ```
6. User reviews preview, confirms import
7. Backend imports valid holdings, merges duplicates
8. Trigger refresh to fetch current prices

### 6.5.2 Broker CSV Export Instructions (show in UI)

**Robinhood:**
1. Open Robinhood app → Account → Statements & History → Export as CSV

**E*Trade:**
1. Log in → Accounts → Portfolio → Download icon → CSV

**Fidelity:**
1. Log in → Accounts & Trade → Portfolio → Download Positions → CSV

### 6.5.3 Merge Logic for Duplicate Tickers

When importing a ticker that already exists in the portfolio:
```python
# Weighted average cost basis
new_total_shares = existing_shares + imported_shares
new_total_cost = (existing_shares * existing_avg_cost) + (imported_shares * imported_avg_cost)
new_avg_cost = new_total_cost / new_total_shares

# Add as new lot
existing_holding.lots.append(HoldingLot(
    purchase_date=import_date or today,
    shares=imported_shares,
    price_per_share=imported_avg_cost,
    total_cost=imported_shares * imported_avg_cost,
))
```

---

## 7. Edge Cases & Error Handling

### 7.0 Broker Connections & Sync
- **SnapTrade free tier exhausted**: Show clear message "5 of 5 connections used. Disconnect one or use CSV import." Don't fail silently.
- **SnapTrade service outage**: Gracefully degrade — show last-synced data, allow manual entry, log the error.
- **OAuth token expiry (SnapTrade)**: SnapTrade handles token refresh internally. If re-auth is needed, show "Reconnect" button with status `requires_reauth`.
- **OAuth token expiry (direct APIs)**: E*Trade tokens expire daily, Schwab tokens expire every 7 days. Implement auto-refresh where possible; prompt user to re-auth when refresh fails.
- **robin_stocks session expiry**: Robinhood sessions expire after ~24h. Mark connection as `requires_reauth`, prompt user to re-enter MFA code.
- **robin_stocks breaking change**: The library is unofficial and can break. Wrap all robin_stocks calls in try/except, fall back to CSV import, show warning.
- **Credential storage**: All broker tokens/secrets must be encrypted at rest using Fernet symmetric encryption. Never log tokens.
- **SnapTrade user deletion**: If a user deletes their account, call `client.authentication.delete_snap_trade_user()` to clean up SnapTrade-side data.
- **Multiple accounts per broker**: SnapTrade may return multiple accounts (e.g., Fidelity IRA + Fidelity brokerage). Create one portfolio per account.
- **Broker connection race condition**: Prevent double-connecting same broker by checking existing connections before init.
- **Disconnect preserves data**: When disconnecting, keep all portfolios, holdings, and transactions. Only revoke broker access.
- **Reconnect re-uses SnapTrade user**: Don't create a new SnapTrade user on reconnect — re-use the existing one for continuity.
- **Webhook validation**: Always validate SnapTrade webhook signatures. Reject unsigned/invalid webhooks with 401.
- **Webhook idempotency**: The same webhook may be delivered multiple times. Use account_id + timestamp to deduplicate.

### 7.0.1 Transaction & Activity Sync
- **Activity deduplication**: Use `external_reference_id` from SnapTrade as unique key. Skip activities already stored.
- **Partial activity history**: Some brokers only provide 90 days of history via SnapTrade. Store all fetched activities — they're the user's permanent record.
- **Missing price on activities**: Some activity types (FEE, TAX, TRANSFER) may not have price/units. Allow null values.
- **Wash sale detection**: When storing a BUY transaction, check if there was a SELL at a loss for the same ticker within the prior 30 days. Set `wash_sale_flag = true` if detected.
- **Cost basis recalculation**: When activities include BUY transactions with different prices, recalculate the holding's `average_cost_basis` from all BUY activities.
- **Stock splits in activities**: SnapTrade may report SPLIT activities. When detected, do NOT double-adjust cost basis (SnapTrade already adjusts positions).
- **Dividend tracking**: Store all DIVIDEND and STOCK_DIVIDEND activities. Sum for annual dividend income in tax summary.
- **Tax lot not available**: Tax lots are disabled by default in SnapTrade. If `tax_lots` is empty, fall back to computing lots from BUY activities.
- **Transaction history on disconnect**: Preserve all transactions even after broker disconnect. They're needed for tax reporting.

### 7.1 Data Fetching
- **yfinance rate limiting**: Implement exponential backoff (1s, 2s, 4s) with max 3 retries
- **Delisted stock**: If yfinance returns no data, mark holding with `warning: "ticker_not_found"` and keep last known price
- **Market closed**: Use `previous_close` instead of `current_price` on weekends/holidays; display "Market Closed" badge
- **Currency mismatch**: All prices assumed USD for MVP; add currency field for future international support
- **Stale cache**: `stock_data` cached for 15 minutes (prices) and 24 hours (fundamentals); show "last updated" timestamp
- **yfinance breaking changes**: The library occasionally changes field names; wrap all field access in try/except with fallback to None

### 7.2 Portfolio Operations
- **Zero shares**: Allow 0 shares (fully sold position) — show in a separate "Closed Positions" section
- **Negative cost basis**: Possible with options; allow it but flag for review
- **Fractional shares**: Support to 6 decimal places (Robinhood supports fractional)
- **Dividend reinvestment**: Handle as new lots with purchase price = reinvestment price
- **Stock splits**: yfinance auto-adjusts historical prices; cost basis must be manually updated by user or auto-detected
- **Ticker changes**: If a company changes ticker (e.g., FB → META), user must manually update; display a warning if ticker lookup fails

### 7.3 CSV Import
- **Empty file**: Return 400 with message "File is empty"
- **Wrong format**: Validate expected columns exist; return helpful error
- **Encoding**: Handle UTF-8, UTF-8-BOM, Latin-1 encodings
- **Large file**: Limit to 1000 rows / 2MB
- **Partial failure**: Import valid rows, skip invalid, return detailed report

### 7.4 Background Refresh
- **Concurrent refresh**: Only one refresh job per user at a time (409 if already running)
- **Cloud Run cold start**: Background task must complete before instance terminates; set reasonable batch sizes
- **Timeout**: Auto-fail jobs older than 5 minutes
- **Partial failure**: If some tickers fail, mark job as "completed_with_errors" and report which tickers failed
- **Stale jobs**: Cron-style cleanup — mark "running" jobs older than 10 minutes as "failed"

### 7.5 Security
- **Portfolio ownership**: Every endpoint must verify `portfolio.user_id == current_user.id`
- **Holdings ownership**: Always check portfolio ownership before accessing holdings
- **No cross-user data**: A user cannot see another user's portfolios or holdings
- **Broker connection ownership**: Every broker-connection endpoint must verify `connection.user_id == current_user.id`
- **Token encryption**: All stored broker API tokens/secrets encrypted with Fernet. Encryption key stored as env var, never in code.
- **SnapTrade user secrets**: The `snaptrade_user_secret` is sensitive — encrypt before storing in Firestore.
- **Direct API credentials**: robin_stocks session tokens, pyetrade OAuth tokens, schwab-py tokens — all encrypted at rest.
- **No password storage**: For Robinhood direct API, authenticate immediately, get session token, discard the password. Never persist user passwords.
- **HTTPS only**: All broker API callbacks must use HTTPS in production.
- **File upload**: Validate MIME type (text/csv), scan for injection in CSV fields
- **Ticker sanitization**: Strip whitespace, uppercase, validate against regex `^[A-Z]{1,5}$` (US stocks) or allow `.` for international (e.g., `BRK.B`)

---

## 8. New Dependencies

### Backend (`requirements.txt` additions)
```
# Market Data
yfinance>=0.2.36
pandas>=2.0.0
numpy>=1.24.0

# Broker Sync — SnapTrade (primary)
snaptrade-python-sdk>=11.0.0

# Broker Sync — Direct APIs (alternative)
robin-stocks>=3.4.0        # Robinhood unofficial API
pyetrade>=2.1.1            # E*Trade official API wrapper
schwab-py>=1.5.0           # Schwab official API wrapper

# Utilities
python-multipart>=0.0.6    # For file uploads
aiofiles>=23.2.1           # Async file handling
cryptography>=41.0.0       # For encrypting stored API tokens
```

### Frontend (`package.json` additions)
```
papaparse              # CSV parsing on frontend (for preview)
@tanstack/react-table  # Powerful data tables with sorting/filtering
```

---

## 9. Implementation Phases

### Phase 1: Foundation (Backend Models + Basic CRUD)
**Files to create/modify:**
1. `backend/app/models/portfolio.py` — All portfolio Pydantic models (includes `data_source`, `broker_connection_id`)
2. `backend/app/models/holding.py` — All holding Pydantic models
3. `backend/app/models/stock_data.py` — Stock data models
4. `backend/app/models/refresh_job.py` — Refresh job models
5. `backend/app/models/broker_connection.py` — Broker connection models
6. `backend/app/services/portfolio_service.py` — Portfolio CRUD
7. `backend/app/services/holding_service.py` — Holding CRUD
8. `backend/app/routers/portfolios.py` — Portfolio + holdings endpoints
9. `backend/app/main.py` — Register new router
10. `backend/app/config.py` — Add SnapTrade + encryption config fields
11. `backend/requirements.txt` — Add new deps (including snaptrade-python-sdk, robin-stocks, pyetrade, schwab-py)
12. `frontend/src/types/investments.ts` — All TypeScript types (including broker connection types)

**Acceptance criteria:**
- Can create/read/update/delete portfolios
- Can add/edit/remove holdings manually
- All endpoints require authentication and enforce ownership
- Unit tests for service layer

### Phase 2: Broker Sync — SnapTrade + Direct APIs (Connect / Disconnect / Refresh / Reconnect)
**Files to create/modify:**
1. `backend/app/services/broker_sync/__init__.py`
2. `backend/app/services/broker_sync/base_provider.py` — Abstract BrokerProvider (includes get_activities, get_tax_lots, disconnect, reconnect)
3. `backend/app/services/broker_sync/snaptrade_provider.py` — SnapTrade integration (positions, activities, tax lots, webhooks, disconnect, reconnect)
4. `backend/app/services/broker_sync/robinhood_provider.py` — robin_stocks integration
5. `backend/app/services/broker_sync/etrade_provider.py` — pyetrade integration
6. `backend/app/services/broker_sync/schwab_provider.py` — schwab-py integration
7. `backend/app/services/broker_sync/broker_sync_service.py` — Orchestrator (includes sync_activities, sync_tax_lots)
8. `backend/app/services/broker_sync/connection_service.py` — Connection lifecycle (connect, disconnect, reconnect)
9. `backend/app/services/transaction_service.py` — Transaction storage, retrieval, deduplication, tax calculations
10. `backend/app/models/transaction.py` — Transaction Pydantic models
11. `backend/app/routers/broker_connections.py` — All broker connection endpoints (including webhook receiver)
12. `backend/app/main.py` — Register broker_connections router
13. `backend/app/utils/encryption.py` — Fernet encryption helpers for token storage

**Acceptance criteria:**
- SnapTrade OAuth flow works end-to-end (init → portal → callback → sync)
- Holdings are pulled from SnapTrade and stored in Firestore
- Transaction history (buy/sell/dividend) is synced and stored in Firestore
- Tax lots are synced when available from SnapTrade
- **Disconnect** flow: revokes broker access, preserves data, marks as disconnected
- **Reconnect** flow: re-authenticates, resumes syncing, pulls missed activities
- **Webhook** endpoint receives SnapTrade push events and triggers auto-sync
- **Auto-refresh toggle**: users can enable/disable webhook-based sync per connection
- Direct API providers (robin_stocks, pyetrade, schwab-py) work for their respective brokers
- All tokens/secrets encrypted at rest
- Sync produces correct diff (added/updated/removed positions)
- Activities are deduplicated by external_reference_id
- Free tier limit (5 connections) is tracked and communicated to user
- Unit tests with mocked broker API responses

### Phase 3: Stock Data & Analysis
**Files to create/modify:**
1. `backend/app/services/stock_data_service.py` — yfinance integration + caching
2. `backend/app/services/portfolio_analysis_service.py` — CAGR, P/E, allocations
3. `backend/app/routers/stocks.py` — Stock data + search endpoints
4. Add analysis endpoints to `backend/app/routers/portfolios.py`
5. `backend/app/main.py` — Register stocks router

**Acceptance criteria:**
- Can fetch and cache stock data from yfinance
- CAGR calculation is accurate for various holding periods
- P/E, P/S, Forward P/E, PEG available for stocks that have them
- Sector allocation calculation works correctly
- Cache invalidation works (15 min price, 24h fundamentals)
- Graceful fallback when yfinance data is incomplete

### Phase 4: CSV Import (Fallback)
**Files to create/modify:**
1. `backend/app/services/csv_parsers/__init__.py`
2. `backend/app/services/csv_parsers/base_parser.py`
3. `backend/app/services/csv_parsers/robinhood_parser.py`
4. `backend/app/services/csv_parsers/etrade_parser.py`
5. `backend/app/services/csv_parsers/fidelity_parser.py`
6. `backend/app/services/csv_parsers/generic_parser.py`
7. Update `backend/app/services/holding_service.py` — import + merge logic
8. Update `backend/app/routers/portfolios.py` — import endpoint

**Acceptance criteria:**
- Each broker parser handles its specific CSV format
- Duplicate tickers are merged with weighted average cost
- Invalid tickers are reported but don't block valid imports
- File size and row limits enforced

### Phase 5: Background Refresh
**Files to create/modify:**
1. `backend/app/services/refresh_service.py` — Job orchestration
2. `backend/app/routers/refresh_jobs.py` — Job status endpoints
3. `backend/app/main.py` — Register refresh router

**Acceptance criteria:**
- Refresh runs in background, returns immediately
- Job progress is trackable
- Concurrent refresh prevention works
- Partial failures are handled gracefully
- All holdings updated with fresh prices after refresh

### Phase 6: Frontend — Portfolio Pages + Broker Connection UI (Connect / Disconnect / Reconnect)
**Files to create/modify:**
1. `frontend/src/pages/Investments.tsx`
2. `frontend/src/pages/PortfolioDetail.tsx`
3. `frontend/src/components/Investments/PortfolioCard.tsx`
4. `frontend/src/components/Investments/PortfolioForm.tsx`
5. `frontend/src/components/Investments/ConnectBrokerModal.tsx` — SnapTrade popup + direct API forms
6. `frontend/src/components/Investments/DisconnectBrokerModal.tsx` — Confirm disconnect with data retention info
7. `frontend/src/components/Investments/BrokerConnectionCard.tsx` — Connection status card with reconnect button
8. `frontend/src/components/Investments/SyncStatusBadge.tsx` — Connected/disconnected/error/syncing badge
9. `frontend/src/components/Investments/AutoRefreshToggle.tsx` — Enable/disable auto-sync per connection
10. `frontend/src/components/Investments/TransactionHistory.tsx` — Transaction list with type/date filters
11. `frontend/src/components/Investments/TaxLotViewer.tsx` — Per-holding tax lot detail view
12. `frontend/src/components/Investments/PortfolioSummaryBar.tsx`
13. `frontend/src/services/investmentApi.ts` — Including brokerConnectionApi, transactionApi
14. `frontend/src/types/investments.ts`
15. `frontend/src/App.tsx` — Add routes (including `/investments/broker-callback`)
16. `frontend/src/components/Layout/Layout.tsx` — Add nav item

**Acceptance criteria:**
- Portfolio list page shows all user portfolios with summary cards
- Can create/edit/delete portfolios
- "Connect Brokerage" flow works (SnapTrade popup opens, callback creates portfolio)
- "Disconnect" flow works with confirmation modal (preserves data, revokes access)
- "Reconnect" flow works for expired connections (re-auth via SnapTrade portal)
- Auto-refresh toggle works per connection
- Connection status shown on portfolio cards (connected/disconnected/last synced/requires reauth)
- Transaction history viewable per portfolio and per holding
- Tax lot detail viewable per holding (when available)
- Navigation works from sidebar

### Phase 7: Frontend — Holdings Table & Analysis
**Files to create/modify:**
1. `frontend/src/components/Investments/HoldingsTable.tsx`
2. `frontend/src/components/Investments/HoldingRow.tsx`
3. `frontend/src/components/Investments/HoldingForm.tsx`
4. `frontend/src/components/Investments/StockDetailDrawer.tsx`
5. `frontend/src/components/Investments/SectorAllocationChart.tsx`
6. `frontend/src/components/Investments/AnalysisPanel.tsx`
7. `frontend/src/components/Investments/StockSearchInput.tsx`

**Acceptance criteria:**
- Holdings table displays all columns from section 5.2
- Sortable by any column
- Expandable rows for additional metrics
- Stock detail drawer shows full fundamental data
- Sector allocation chart renders correctly
- Green/red color coding for gains/losses

### Phase 8: Frontend — CSV Import & Refresh
**Files to create/modify:**
1. `frontend/src/components/Investments/CSVImportModal.tsx`
2. `frontend/src/components/Investments/RefreshButton.tsx`
3. Update `frontend/src/pages/PortfolioDetail.tsx` — integrate import + refresh

**Acceptance criteria:**
- CSV import modal with broker selection and file upload
- Preview before confirming import
- Refresh button shows spinner while running
- Polling stops when job completes
- Data auto-refetches after refresh completes

### Phase 9: Testing & Polish
**Files to create/modify:**
1. `backend/tests/test_portfolios.py`
2. `backend/tests/test_holdings.py`
3. `backend/tests/test_stock_data.py`
4. `backend/tests/test_csv_parsers.py`
5. `backend/tests/test_analysis.py`
6. `backend/tests/test_broker_sync.py` — Mock SnapTrade, robin_stocks, pyetrade, schwab-py responses
7. `backend/tests/test_broker_connections.py` — Connection lifecycle tests (connect, disconnect, reconnect)
8. `backend/tests/test_transactions.py` — Transaction storage, dedup, tax calculations
9. `backend/tests/test_webhook.py` — SnapTrade webhook validation + auto-sync trigger
10. Update `CONTEXT.md` — Add investment tracking docs
11. Update `README.md`

### Phase 10: Tax Data & Reporting Foundation (NEW)
**Files to create/modify:**
1. `backend/app/services/tax_service.py` — Tax calculations (realized gains, short/long term split, wash sales)
2. `backend/app/routers/tax.py` — Tax summary and cost basis endpoints
3. `frontend/src/components/Investments/TaxSummaryPanel.tsx` — Year-to-date tax overview
4. `frontend/src/components/Investments/CostBasisDetail.tsx` — Per-holding cost basis breakdown
5. `frontend/src/pages/TaxOverview.tsx` — Dedicated tax overview page (optional)

**Acceptance criteria:**
- Tax summary endpoint returns: realized gains/losses (YTD), short-term vs long-term breakdown, dividend income (qualified vs ordinary), total fees
- Cost basis detail shows per-lot breakdown with purchase date, holding period, gain/loss
- Wash sale warnings flagged on applicable transactions
- Works correctly for disconnected portfolios (uses stored transaction history)
- All data sourced from stored transactions — no live broker call needed for tax reports

---

## 10. Firestore Security Rules Updates

Add to `terraform/main/firestore_rules.tf`:

```
match /portfolios/{portfolioId} {
  allow read, update, delete: if request.auth != null && resource.data.user_id == request.auth.uid;
  allow create: if request.auth != null;
}

match /holdings/{holdingId} {
  // Holdings are accessed through portfolio ownership check in backend
  allow read, write: if request.auth != null;
}

match /broker_connections/{connectionId} {
  allow read, update, delete: if request.auth != null && resource.data.user_id == request.auth.uid;
  allow create: if request.auth != null;
  // Note: sensitive fields (snaptrade_user_secret, api_credentials) are encrypted
}

match /transactions/{transactionId} {
  allow read: if request.auth != null && resource.data.user_id == request.auth.uid;
  allow write: if false; // Backend only — transactions are system-generated from broker sync
}

match /stock_data/{ticker} {
  // Shared cache - any authenticated user can read
  allow read: if request.auth != null;
  // Only backend service account writes
  allow write: if false;
}

match /refresh_jobs/{jobId} {
  allow read: if request.auth != null && resource.data.user_id == request.auth.uid;
  allow write: if false; // Backend only
}
```

---

## 11. Firestore Indexes

Add compound indexes for:
```
portfolios: (user_id ASC, created_at DESC)
portfolios: (broker_connection_id ASC)
holdings: (portfolio_id ASC, ticker ASC)
holdings: (user_id ASC, ticker ASC)
stock_data: (last_updated ASC)  // For cache cleanup
refresh_jobs: (user_id ASC, created_at DESC)
broker_connections: (user_id ASC, broker ASC)
broker_connections: (user_id ASC, provider ASC)
transactions: (portfolio_id ASC, trade_date DESC)
transactions: (user_id ASC, ticker ASC, trade_date DESC)
transactions: (portfolio_id ASC, type ASC, trade_date DESC)
transactions: (holding_id ASC, trade_date DESC)
transactions: (user_id ASC, external_reference_id ASC)  // For deduplication
```

---

## 12. Future Enhancements (Out of Scope for MVP)

- **Real-time price streaming** via WebSocket (e.g., Finnhub free tier)
- **Historical portfolio value tracking** (daily snapshots for time-series charts)
- **Options tracking** (calls, puts, Greeks)
- **Crypto portfolio** (via CoinGecko free API)
- **Tax lot accounting** (FIFO, LIFO, specific lot for capital gains) — *partially implemented*: tax lots stored from SnapTrade, full selection logic TBD
- **Automated alerts** ("AAPL dropped 5% today", "Dividend payment received")
- **Family portfolio view** (opt-in aggregate view across family members)
- **PDF report generation** (monthly/quarterly portfolio report + tax summary export)
- **Benchmark comparison** (portfolio vs S&P 500, QQQ)
- **International stocks** (currency conversion, foreign exchange)
- **Scheduled auto-sync** (daily broker sync via Cloud Scheduler → Cloud Tasks — *partially covered by SnapTrade webhooks*)
- **SnapTrade webhooks** — *implemented for auto-refresh*; extend to cover ACCOUNT_DELETED, CONNECTION_BROKEN events
- **Transaction history import** (buy/sell history from brokers for accurate lot tracking) — *implemented via SnapTrade Activities API*
- **Plaid integration** (alternative to SnapTrade if more connections needed — pay-as-you-go)
- **Tax form generation** (Schedule D / Form 8949 data export for filing)
- **Capital gains estimator** ("what if I sell X shares today?" tax impact calculator)
- **Dividend calendar** (upcoming ex-dividend dates for holdings)

---

## 13. Key Implementation Notes for Copilot

1. **Follow existing patterns**: Look at `expense_service.py`, `expenses.py` router, and expense models as templates. The investment code should follow identical patterns for Firestore access, error handling, and response formatting.

2. **Authentication**: Always use `current_user: User = Depends(get_current_user)` on every endpoint. Check `portfolio.user_id == current_user.id` for ownership.

3. **Firestore**: Use the existing `get_firestore_client()` singleton. Follow the same document creation pattern (`.document()` for auto-ID, `.set()` for create, `.update()` for partial updates).

4. **Error handling**: Use FastAPI's `HTTPException` with appropriate status codes. Return 404 for not found, 403 for forbidden, 409 for conflicts, 400 for validation errors.

5. **Models**: Use Pydantic v2 style (`model_dump()` instead of `.dict()`). Follow the existing `Base → Create → Update → Response` model hierarchy.

6. **Frontend**: Use TailwindCSS for styling, Heroicons for icons, react-hook-form for forms, react-hot-toast for notifications, @tanstack/react-query for data fetching (all already installed).

7. **Testing**: Use pytest + pytest-asyncio. Mock Firestore with the existing conftest patterns. Mock yfinance responses for stock data tests.

8. **Free/cheap services only**: Use SnapTrade free tier (5 connections), robin_stocks/pyetrade/schwab-py (all free), yfinance + SEC EDGAR for market data. Do NOT use Alpha Vantage, Polygon, IEX Cloud, or any paid market data provider.

9. **Investments are per-user, NOT per-family**: Unlike expenses which are family-scoped, portfolios belong to individual users.

10. **Background tasks**: Use `asyncio.create_task()` for MVP. Do not add Celery, Redis, or RabbitMQ.

11. **Broker sync priority**: SnapTrade first (unified, no credential storage), direct APIs second (more data but more setup), CSV last (universal fallback).

12. **Token encryption**: Use `cryptography.fernet.Fernet` for encrypting broker tokens at rest. Generate key via `Fernet.generate_key()` and store as `BROKER_TOKEN_ENCRYPTION_KEY` env var.

13. **SnapTrade SDK**: Use the official `snaptrade-python-sdk` package. Initialize with `client_id` and `consumer_key` from env vars. See https://docs.snaptrade.com for API reference.

14. **Store ALL activities**: When syncing from SnapTrade, persist every transaction (BUY, SELL, DIVIDEND, FEE, etc.) in the `transactions` collection. This is the user's permanent audit trail for tax purposes — never delete transactions even when a broker is disconnected.

15. **Activity deduplication**: Use `external_reference_id` from SnapTrade as the unique key. Before inserting a transaction, check if one with the same `external_reference_id` already exists for this portfolio.

16. **Tax lot priority**: Use SnapTrade's `tax_lots` field on positions when available (contact SnapTrade support to enable). Fall back to computing lots from stored BUY activities when tax lots are not available.

17. **Disconnect ≠ Delete**: Disconnecting a broker revokes API access and stops auto-sync, but preserves all portfolios, holdings, and transactions. The user can still view their data and manually edit holdings.

18. **Webhook security**: Validate SnapTrade webhook signatures using the `SNAPTRADE_WEBHOOK_SECRET` env var. Reject any webhook that fails signature validation.

19. **Auto-refresh is opt-in per connection**: Default to enabled on new connections. Users can disable via the AutoRefreshToggle component. When disabled, webhooks are ignored for that connection.
