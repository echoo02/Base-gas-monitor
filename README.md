# base_gas_monitor.py
import requests
import time
import csv
from datetime import datetime

# Base RPC endpoint
BASE_RPC = "https://mainnet.base.org"

# Function to get gas price from Base
def get_base_gas_price():
    payload = {
        "jsonrpc": "2.0",
        "method": "eth_gasPrice",
        "params": [],
        "id": 1
    }
    response = requests.post(BASE_RPC, json=payload)
    result = response.json()
    gas_price_wei = int(result["result"], 16)
    gas_price_gwei = gas_price_wei / 1e9
    return gas_price_gwei

# CSV file to store data
CSV_FILE = "base_gas_prices.csv"

# Ensure CSV has headers if new
try:
    with open(CSV_FILE, "x", newline="") as file:
        writer = csv.writer(file)
        writer.writerow(["timestamp", "gas_price_gwei"])
except FileExistsError:
    pass

print("🔍 Monitoring Base gas fees... Press Ctrl+C to stop.")

try:
    while True:
        gas_price = get_base_gas_price()
        timestamp = datetime.utcnow().isoformat()
        with open(CSV_FILE, "a", newline="") as file:
            writer = csv.writer(file)
            writer.writerow([timestamp, gas_price])
        print(f"[{timestamp}] Gas Price: {gas_price:.2f} Gwei")
        time.sleep(60)  # fetch every 60 seconds
except KeyboardInterrupt:
    print("\n✅ Monitoring stopped. Data saved to", CSV_FILE)
