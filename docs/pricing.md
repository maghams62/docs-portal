### Free Tier Rate Limits

> 📌 **Free Tier Limit:** 1000 requests per day

All API keys created on the Free Tier can issue up to **1000 requests per rolling 24-hour window**. If the limit is exceeded, the API returns:

- `429 Too Many Requests`
- `X-Rate-Limit-Remaining: 0`
