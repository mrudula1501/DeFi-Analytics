# ⛓️ DeFi Analytics & Risk Assessment

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)](https://postgresql.org)
[![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=flat&logo=python&logoColor=white)](https://python.org)
[![BigQuery](https://img.shields.io/badge/Google_BigQuery-669DF6?style=flat&logo=googlebigquery&logoColor=white)](https://cloud.google.com/bigquery)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)](https://pandas.pydata.org)
[![License](https://img.shields.io/badge/License-MIT-10B981?style=flat)](LICENSE)

Relational database system for analyzing decentralized finance (DeFi) activities on the Ethereum blockchain. Detects suspicious patterns, large token movements, and risk indicators across **10K+ token transfer records** sourced from Google BigQuery.

---

## 🎯 Key Accomplishments

| Metric | Value |
|--------|-------|
| Database Normalization | BCNF (Boyce-Codd Normal Form) |
| Query Performance | 50–60% faster with indexing |
| Data Integrity | 7 foreign key constraints, 3 domain checks |
| Risk Detection | 4 suspicious pattern types identified |
| Records Analyzed | 10,000+ Ethereum token transfers |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                   DATA SOURCE                                    │
│  Google BigQuery → Ethereum token_transfers public dataset       │
└──────────────────────────┬──────────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                  ETL PIPELINE (Python)                           │
│  • Extract from BigQuery API                                     │
│  • Clean and normalize addresses                                 │
│  • Transform to relational schema                               │
└──────────────────────────┬──────────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│               POSTGRESQL DATABASE (BCNF)                         │
│                                                                  │
│  ┌─────────────┐   ┌─────────────┐   ┌─────────────┐           │
│  │   wallets   │   │   tokens    │   │  transfers  │           │
│  │  (address,  │   │  (contract, │   │  (from, to, │           │
│  │   label,    │   │   symbol,   │   │   amount,   │           │
│  │   type)     │   │   decimals) │   │   block)    │           │
│  └──────┬──────┘   └──────┬──────┘   └──────┬──────┘           │
│         └─────────────────┼─────────────────┘                   │
│                           ▼                                     │
│               ┌─────────────────────┐                          │
│               │   risk_assessments  │                          │
│               │  (wallet, score,    │                          │
│               │   flags, timestamp) │                          │
│               └─────────────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RISK ANALYSIS QUERIES                         │
│  • Large transfer detection (>threshold)                        │
│  • Wallet concentration analysis                                │
│  • Rapid successive transfers (velocity)                        │
│  • Circular transaction patterns                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📊 Risk Pattern Detection

| Risk Pattern | Detection Method | Flag |
|-------------|-----------------|------|
| Large transfers | Amount > 2σ from mean | HIGH |
| Wallet concentration | Top 10 wallets > 70% volume | MEDIUM |
| Transfer velocity | >50 transfers in 1 hour | HIGH |
| Circular flows | A→B→C→A within 24h | CRITICAL |

---

## 🚀 Quick Start

### Prerequisites

- PostgreSQL 14+
- Python 3.9+
- Google Cloud account (for BigQuery access)

### Installation

```bash
git clone https://github.com/mrudula1501/DeFi-Analytics.git
cd DeFi-Analytics

pip install -r requirements.txt
```

### Database Setup

```bash
# 1. Create database
createdb defi_analytics

# 2. Run schema (creates all tables, indexes, constraints)
psql -U postgres -d defi_analytics -f sql/create.sql

# 3. Load data
psql -U postgres -d defi_analytics -f sql/load.sql

# 4. Run sample risk query
psql -U postgres -d defi_analytics -c "SELECT * FROM risk_summary LIMIT 10;"
```

### BigQuery Data Pull

```python
from src.data_loader import BigQueryLoader

loader = BigQueryLoader(project_id='your-gcp-project')

# Pull 10K token transfers
df = loader.fetch_transfers(
    token_address='0xa0b86991c6218b36c1d19d4a2e9eb0ce3606eb48',  # USDC
    start_block=18000000,
    limit=10000
)

df.to_csv('data/raw/transfers.csv', index=False)
```

---

## 🗄️ Database Schema

### Core Tables

```sql
-- Wallet registry
CREATE TABLE wallets (
    address     VARCHAR(42) PRIMARY KEY,
    label       VARCHAR(100),
    type        VARCHAR(20) CHECK (type IN ('EOA', 'contract', 'exchange', 'unknown')),
    first_seen  TIMESTAMP,
    risk_score  DECIMAL(5,4)
);

-- Token contracts
CREATE TABLE tokens (
    contract_address  VARCHAR(42) PRIMARY KEY,
    symbol            VARCHAR(20) NOT NULL,
    name              VARCHAR(100),
    decimals          INTEGER CHECK (decimals BETWEEN 0 AND 18),
    total_supply      NUMERIC
);

-- Transfer events
CREATE TABLE transfers (
    tx_hash     VARCHAR(66) PRIMARY KEY,
    from_addr   VARCHAR(42) REFERENCES wallets(address),
    to_addr     VARCHAR(42) REFERENCES wallets(address),
    token       VARCHAR(42) REFERENCES tokens(contract_address),
    amount      NUMERIC NOT NULL,
    block_num   INTEGER NOT NULL,
    timestamp   TIMESTAMP NOT NULL
);
```

### Sample Risk Query

```sql
-- Detect wallets with unusually high transfer velocity
SELECT
    from_addr,
    COUNT(*) AS transfer_count,
    SUM(amount) AS total_volume,
    MAX(amount) AS max_single_transfer,
    ROUND(AVG(amount), 2) AS avg_transfer
FROM transfers
WHERE timestamp >= NOW() - INTERVAL '1 hour'
GROUP BY from_addr
HAVING COUNT(*) > 50
ORDER BY transfer_count DESC;
```

---

## 📁 Project Structure

```
DeFi-Analytics/
├── sql/
│   ├── create.sql             # Schema + indexes + constraints
│   ├── load.sql               # Data insertion scripts
│   └── queries/
│       ├── risk_assessment.sql
│       ├── wallet_analysis.sql
│       └── pattern_detection.sql
├── src/
│   ├── data_loader.py         # BigQuery extraction
│   ├── transformer.py         # ETL logic
│   └── risk_engine.py         # Risk scoring
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_risk_analysis.ipynb
│   └── 03_pattern_detection.ipynb
├── data/
│   ├── raw/                   # BigQuery exports
│   └── processed/             # Cleaned CSVs
├── requirements.txt
└── README.md
```

---

## 🔮 Roadmap

- [ ] Real-time streaming from Ethereum mempool
- [ ] Graph database (Neo4j) for transaction network analysis
- [ ] ML risk scoring model (Random Forest on wallet features)
- [ ] Streamlit dashboard for interactive risk monitoring
- [ ] Multi-chain support (Polygon, Arbitrum)

---

## 📚 References

- Ethereum public dataset: https://cloud.google.com/blog/products/data-analytics/ethereum-bigquery-public-dataset-smart-contract-analytics
- PostgreSQL BCNF: https://www.postgresql.org/docs/
- DeFi analytics research: https://arxiv.org/abs/2101.08778

---

## 📄 License

MIT License — see [LICENSE](LICENSE)

---

## 📬 Contact

**Mrudula Deshmukh**

[![GitHub](https://img.shields.io/badge/GitHub-mrudula1501-181717?style=flat&logo=github)](https://github.com/mrudula1501)
[![Portfolio](https://img.shields.io/badge/Portfolio-mrudula1501.github.io-10B981?style=flat&logo=githubpages&logoColor=white)](https://mrudula1501.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-dmrudula-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/dmrudula/)
[![Email](https://img.shields.io/badge/Email-mrudulad25@gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:mrudulad25@gmail.com)
