# Quickstart
1. Create an investopedia account if you don't already have one
2. Copy/rename credentials_example.json to credentials.json (credentials.json should be in .gitignore so you don't inadvertently share your login with the world)
3. Edit credentials.json and replace the example username and password with your personal one.

### Setup environment

This may differ depending on your system.  

```
git clone https://github.com/dchrostowski/investopedia_simulator_api.git
cd investopedia_simulator_api
pip install virtualenv
which python3
virtualenv -p /path/to/python3 ./venv
source venv/bin/activate
pip install -r requirements.txt
python exmaple.py
```

### Get portfolio information
```
from investopedia_api import InvestopediaApi

client = InvestopediaApi({"username": "you@example.org", "password": "yourpassword"})
portfolio = client.portfolio
print("account value: %s" % portfolio.account_value)
print("cash: %s" % portfolio.cash)
print("buying power: %s" % portfolio.buying_power)
print("annual return pct: %s" % portfolio.annual_return_pct)
```
### Get stock quote
```
quote = client.get_stock_quote('GOOGL')
print(quote.name)
print(quote.symbol)
print(quote.last)
```
### Buy stock
```
trade = client.StockTrade('GOOGL',10,'buy')
trade_info = trade.validate()
if trade.validated:
    print(trade_info)
    trade.execute()
```
See [StockTrade](https://github.com/dchrostowski/investopedia_simulator_api/wiki/StockTrade)
### Get option chain lookup
```
lookup = client.get_option_chain('MSFT')
print(lookup)
```
### Search option chain
```
lookup = client.get_option_chain('MSFT')
# gets all MSFT options for May 2019
for chain in lookup.search_by_month_and_year(5,2019):
    for call in chain.calls:
        print(call)
    for put in chain.puts:
        print(put)
```
### Buy an option
```
lookup = client.get_option_chain('MSFT')
option_contract = lookup.get('MSFT2115A120')
option_trade = client.OptionTrade(option_contract,10,trade_type='buy to open')
```
### More examples
See `example.py` for more examples.