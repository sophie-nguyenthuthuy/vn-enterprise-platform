# VN Enterprise Platform

**Vietnam has ~1.8 million registered businesses. OpenCorporates has 84,000 of them.**

This is the open infrastructure to build the rest — a production-grade data pipeline that crawls Vietnamese enterprise registries, resolves entity identities, and serves verified company data at scale.

→ **[Live demo](docs/demo/index.html)** · [API docs](http://localhost:8000/docs) · [Blog: the MST insight](docs/blog/mst-iterator.md)

---

## What it returns

```
GET /orgs?q=FPT

{
  "org_name":          "CÔNG TY CỔ PHẦN FPT",
  "international_name":"FPT Corporation",
  "enterprise_code":   "0101248141",     ← verified 10-digit MST
  "sector":            "Telecom & Technology",
  "hq_province":       "Hà Nội",
  "hq_address":        "17 Duy Tân, Cầu Giấy, Hà Nội",
  "latitude":          21.026,
  "longitude":         105.844,          ← geocoded from esgoo.net
  "verification_status":"VERIFIED",
  "confidence_score":  0.98
}
```

---

## The key insight: Vietnam's tax codes are structured

Every Vietnamese enterprise MST is a 10-digit number where the first two digits encode the province:

```
0101248141
├── 01  → Hà Nội
├── 1   → main enterprise (2–9 = branch/subsidiary)
└── 0248141 → sequential registration number
```

This means you can systematically crawl the entire registry without a sitemap or pagination API.
The platform's `MSTIterator` generates and fetches all **3.86M addressable MSTs** across all 63 provinces.
TP. Hồ Chí Minh alone has ~900,000 active registrations.

```python
from crawler.mst_iterator import MSTIterator

# Generates 7910000001, 7910000002, … 7910900000
for mst in MSTIterator(provinces=["79"], end_seq=900_000):
    result = connector.fetch(mst)
```

---

## 30 seconds to first data

```bash
git clone https://github.com/your-org/vn-enterprise-platform
cd vn-enterprise-platform
cp .env.example .env

docker compose up -d        # PostgreSQL + Redis + OpenSearch + FastAPI
python quickstart_crawl.py  # ~15 min: 30 known seeds + 6k MST scan + exchange-listed
python -m db.load_silver --dir ./data/silver
```

Open `http://localhost:3000` — stats dashboard with real data.

---

## Adding a source in 20 lines

The connector abstraction is the reusable core. Every source returns a `RawEnvelope` — adding a source never touches matching, review, or publish code.

```python
from crawler.connectors.base import BaseConnector, RawEnvelope

class MyRegistryConnector(BaseConnector):
    SOURCE_NAME = "my-registry"
    SOURCE_TYPE = "registry"   # trust: exchange > registry > official > directory
    DEFAULT_DELAY = 1.0

    def _fetch_raw(self, tax_code: str) -> RawEnvelope | None:
        resp = self._session.get(f"https://my-registry.vn/api/{tax_code}")
        if resp.status_code != 200:
            return None
        data = resp.json()
        return RawEnvelope(
            tax_code=data["mst"],
            org_name=data["ten"],
            address=data["dia_chi"],
            latitude=float(data.get("lat") or 0) or None,
            source_name=self.SOURCE_NAME,
            source_type=self.SOURCE_TYPE,
        )
```

Register in `bulk_runner.py`:
```python
CONNECTOR_MAP["my-registry"] = (MyRegistryConnector, {"delay": 1.0})
```

---

## Free data sources (no auth required)

| Source | Endpoint | Gives you | Safe rate |
|---|---|---|---|
| **esgoo.net** | `GET /api-mst/{mst}.htm` | Name, address, phone, rep, **lat/lon**, business lines | 1 req/s |
| **VietQR** | `GET api.vietqr.io/v2/business/{mst}` | Name, intl name, short name, address | 1 req/s |
| **thongtindoanhnghiep.co** | `GET /api/company/{mst}` | Directors, industries, founding date | 0.4 req/s |
| **masothue.com** | HTML search | Name → MST discovery | 0.5 req/s |
| **SSI iBoard** | `GET /dchart/api/1.1/defaultAllStocks` | 1,650+ listed tickers (HOSE+HNX+UPCoM) | bulk |
| **VNDirect** | `GET /finfo-api/v4/company_profiles` | Listed company profiles with tax codes | 2 req/s |

---

## Entity resolution scoring

Every match decision is explainable — no black box:

```python
IdentityScoreBreakdown(
    name_similarity=0.91,           # rapidfuzz token_set_ratio
    alias_similarity=0.78,          # stripped of legal/generic stop-words
    province_match=1.0,             # 1.0 = match, 0.0 = mismatch
    address_overlap=0.7,            # token overlap post-normalisation
    source_trust=1.0,               # exchange=1.0, registry=0.8, directory=0.6
    location_conflict_penalty=0.0,
    legal_form_conflict_penalty=0.0,
    final=0.893
)
# >= 0.92 → auto-verify  |  0.80–0.92 → human review  |  < 0.80 → hold
```

---

## Full crawl

```bash
# Overnight: all provinces, dual-source cross-validation
python -m crawler.bulk_runner \
  --all-provinces           \
  --count 50000             \
  --connectors esgoo vietqr \
  --workers 3               \
  --checkpoint ./data/checkpoint.json

python -m db.dq_validator --dir ./data/silver
python -m db.load_silver --dir ./data/silver
python -m db.opensearch_loader --setup-index --load
```

---

## Services

| Service | URL | Credentials |
|---|---|---|
| Stats dashboard + Review UI | http://localhost:3000 | — |
| FastAPI + Swagger | http://localhost:8000/docs | — |
| Airflow | http://localhost:8080 | admin / admin |
| Celery Flower | http://localhost:5555 | — |
| OpenSearch | http://localhost:9200 | — |

---

## Tests

```
109 passing · pytest tests/ -v

test_integration.py   32 tests  real Vietnamese companies end-to-end
test_workers/         46 tests  crawler, normaliser, merge, DQ, pipeline
test_matcher/         22 tests  scoring engine, identity linker
test_api/              9 tests  FastAPI endpoints
```

---

## Why this exists

Vietnam is a $430B economy growing at 6–7%/year. Enterprise data is scattered across dozens of provincial portals in Vietnamese with no unified English-accessible registry. OpenCorporates has 84,000 records from a 2019 snapshot. This platform addresses the full 3.86M MST space.

**License:** MIT · Data from public Vietnamese government registries.
# vn-enterprise-platform
