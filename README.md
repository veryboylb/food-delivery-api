# Food Delivery Price Intelligence API

**Bounty:** https://github.com/bolivian-peru/marketplace-service-template/issues/76  
**Bounty Amount:** $50 USD

## Features

- Search restaurants by keyword/location
- Extract: menus, prices, delivery fees, ratings, delivery times
- Compare prices across Uber Eats, DoorDash, Grubhub
- Mobile proxy support
- x402 payment integration ready

## Usage

```bash
pip install -r requirements.txt
python main.py
```

## Endpoints

| Endpoint | Description |
|----------|-------------|
| `GET /search?query=pizza&address=10001` | Search restaurants |
| `GET /compare?item=pizza&location=New+York` | Compare prices across platforms |
| `GET /health` | Health check |

## Example Response

```json
{
  "query": "pizza",
  "address": "10001",
  "count": 3,
  "restaurants": [
    {
      "name": "Joe's Pizza",
      "platform": "ubereats",
      "rating": 4.5,
      "delivery_fee": 399,
      "delivery_time_min": 25
    }
  ]
}
```

## License

MIT
