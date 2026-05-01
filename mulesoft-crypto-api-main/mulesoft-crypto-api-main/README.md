# 🪙 MuleSoft Crypto Currency API

Live cryptocurrency price API built using MuleSoft Anypoint Studio!

## 🛠️ Tech Stack
- MuleSoft Anypoint Studio
- RAML 1.0
- DataWeave 2.0
- CoinGecko API (Free, No API Key needed)
- Postman

## 📌 API Endpoints
| Endpoint | Description |
|----------|-------------|
| GET /api/crypto?coin=bitcoin | Single coin live price |
| GET /api/crypto/multiple?coins=bitcoin,ethereum | Multiple coins |

## ✅ Sample Response
{
  "coin": "bitcoin",
  "price_usd": 84523.00,
  "market_cap_usd": 1672345678901,
  "change_24h_percent": -1.23,
  "status": "success"
}

## 💡 What I Learned
- RAML First API Design approach
- DataWeave 2.0 Transformation
- APIkit Router in MuleSoft
- Error Handling (400, 404, 500)
- Always save query params to vars before HTTP calls!
