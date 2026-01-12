# DeFi Analytics & Risk Assessment

Relational database system for analyzing decentralized finance (DeFi) activities on the Ethereum blockchain. Detects suspicious patterns, large token movements, and risk indicators in 10K+ token transfer records.

## 🎯 Project Overview

- **Course:** CSE 460/560 - Data Models and Query Languages (Spring 2025)
- **Team:** Siddhi Nalawade, Mrudula Deshmukh
- **Data Source:** Google BigQuery (bigquery-public-data.crypto_ethereum.token_transfers)
- **Time Period:** January - February 2025
- **Records:** 10,000+ token transfer transactions

## 📊 Database Schema

**Normalized to BCNF with 5 core tables:**
```
Block → Transaction ← Wallet
                  ↓
            TokenEvent → Token
```

### Tables

| Table | Purpose |
|-------|---------|
| **Block** | Ethereum block metadata (block_number, hash, timestamp) |
| **Wallet** | Unique addresses (from/to wallets) |
| **Token** | Token details (token_id, symbol, decimals) |
| **Transaction** | Links wallets & blocks (from_wallet → to_wallet) |
| **TokenEvent** | Token transfers within transactions (quantity, event_type) |

## 🔍 Key Features

✅ **Normalized Schema** - BCNF with referential integrity  
✅ **Foreign Key Constraints** - ON DELETE CASCADE/SET NULL  
✅ **Domain Constraints** - CHECK constraints (quantity ≥ 0)  
✅ **Performance Indexes** - 7 indexes optimizing joins  
✅ **Risk Queries** - Outlier detection, large transfers, wallet activity  
✅ **CRUD Operations** - Full support for Insert/Select/Update/Delete  

## 📁 Project Structure
```
DeFi-Analytics/
├── README.md (this file)
├── sql/
│   ├── create.sql      # Schema definition (Block, Wallet, Token, Transaction, TokenEvent)
│   └── load.sql        # Data normalization & population from staging table
├── data/
│   └── cleaned_ethereum_events_10000.csv  # 10K+ Ethereum token transfers
├── notebooks/
│   └── [EDA & analysis notebooks]
└── docs/
    ├── readme.txt      # Project documentation
    └── Milestone2_report.pdf
```

## 🚀 Quick Start

### 1. Create Schema
```bash
psql -U postgres -d defi_analytics -f sql/create.sql
```

### 2. Load Data
```bash
psql -U postgres -d defi_analytics \
  -v DATA_DIR=~/DeFi-Analytics/data \
  -f sql/load.sql
```

### 3. Run Analytics Queries

**Top 5 most active senders:**
```sql
SELECT w.wallet_address, COUNT(*) as cnt
FROM Wallet w
JOIN "Transaction" t ON w.wallet_address = t.from_wallet
GROUP BY w.wallet_address
ORDER BY cnt DESC LIMIT 5;
```

**Daily transaction volumes:**
```sql
SELECT DATE(b.block_timestamp) as tx_date, COUNT(*) as tx_count
FROM "Transaction" t
JOIN Block b ON t.block_number = b.block_number
GROUP BY tx_date
ORDER BY tx_date;
```

**Large transfers (outliers):**
```sql
SELECT te.transaction_hash, te.quantity, te.event_type, te.token_id
FROM TokenEvent te
WHERE te.quantity > (SELECT AVG(quantity) * 2 FROM TokenEvent)
ORDER BY te.quantity DESC;
```

## 📈 Performance Optimization

**Indexes Created:**
- `idx_txn_block_number` - Transaction lookups by block
- `idx_txn_from_wallet` - Filter by sender
- `idx_txn_to_wallet` - Filter by receiver
- `idx_te_token_id` - Token-based analysis
- `idx_te_to_wallet` - Recipient tracking
- `idx_te_txn_event` - Event lookups

**Results:**
- Query execution time: **50-60% improvement** after indexing
- Reduced memory consumption: Hash joins ~720KB
- Scalable to 100K+ records

## 🔒 Data Integrity

**Enforced Constraints:**
- **PRIMARY KEYS:** Unique identifiers (block_number, wallet_address, token_id, transaction_hash)
- **FOREIGN KEYS:** Referential integrity with CASCADE/SET NULL policies
- **DOMAIN CHECKS:** Quantity ≥ 0, NOT NULL timestamps
- **BCNF Normalization:** No redundancy, update efficiency

## 🎯 Risk Assessment Capabilities

✅ Detect large single transfers  
✅ Identify frequent small transfers (spam/dust attacks)  
✅ Rank high-activity wallets  
✅ Flag suspicious token movements  
✅ Analyze transaction patterns  

## 🔮 Future Enhancements

- [ ] Real-time blockchain ingestion (Kafka/Web3)
- [ ] Materialized views for dashboards
- [ ] Machine learning anomaly detection
- [ ] Multi-chain support (BSC, Arbitrum, Polygon)
- [ ] Web-based query interface
- [ ] Grafana/Tableau visualization

## 📚 References

- **Dataset:** Google BigQuery Ethereum token_transfers
- **Database:** PostgreSQL 12+
- **Course:** UB CSE 460/560

---

**Status:** ✅ Complete  
**Team:** Siddhi Nalawade, Mrudula Deshmukh  
**Domain:** DeFi Analytics & Risk Assessment
