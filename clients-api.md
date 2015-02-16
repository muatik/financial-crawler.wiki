# Common Client Methods
### getStock(stockCode)
This method fetches the stock price from internet and returns it. `stockCode` argument must vary according to chosen client, so that make sure it is valid.

```python
from parapul impor clients
# fetches facebook's price
print clients.MarketWatch.getStock("FB")

{
  "date": "2015-02-16T14:54:45.788342+00:00",
  "price": 75.7
}
```

### getParitiy(parityCode)
This method fetches the stock price from internet and returns it. `stockCode` argument must vary according to chosen client, so that make sure it is valid.

```python
from parapul impor clients
# fetches euro/usd parity
print clients.Google.getParity("eurousd")

{
  "date": "2015-02-16T14:54:45.788342+00:00",
  "price": 1.16
}
```

### getOil()
# Available Clients
## 1. Marketwatch Client
## 2. Google Client
## 3. TWSJ Client
## 4. Bigpara Client
## 5. Uzmanpara Client
## 6. Uzmanpara Client