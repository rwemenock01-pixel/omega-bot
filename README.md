import streamlit as st
import requests, time, random, threading, os

API_KEY = os.environ.get("CLOB_API_KEY", "")
if not API_KEY:
    st.error("Set CLOB_API_KEY in Streamlit Secrets.")
    st.stop()

STARTING_BALANCE  = 8.0
DUMP_THRESHOLD    = 0.45
HEDGE_TARGET      = 0.97
BINARY_THRESHOLD  = 0.998
BALANCE_USAGE_PCT = 0.95
MAX_POSITION_USDC = 5.0
FEE_RATE          = 0.02
SCAN_INTERVAL_SEC = 5

CLOB_HOST = "https://clob.polymarket.com"
GAMMA_URL = "https://gamma-api.polymarket.com/query"
QUERY = """{ markets(first:500, where:{isActive:true, isBinary:true}) { id question outcomes clobTokenIds volume } }"""

def get_best_ask(token_id):
    headers = {"Authorization": f"Bearer {API_KEY}"}
    for _ in range(2):
        try:
            resp = requests.get(f"{CLOB_HOST}/book?token_id={token_id}", headers=headers, timeout=2)
            if resp.status_code==200:
                asks = resp.json().get("asks",[])
                if asks: return float(asks[0]["price"]), float(asks[0]["size"])
        except: time.sleep(0.3)
    return None, 0.0

def fetch_markets():
    try:
        resp = requests.post(GAMMA_URL, json={"query": QUERY}, timeout=12)
        if resp.status_code==200: return resp.json()["data"]["markets"]
    except: pass
    return []

def find_updown(markets):
    u = {}
    for m in markets:
        q = m.get("question","").lower()
        if "15-minute" in q:
            tokens = m.get("clobTokenIds",[])
            if len(tokens)==2:
                asset = q.split()[0].upper()
                if asset not in u: u[asset] = {"up_id": tokens[0], "down_id": tokens[1]}
    return u

class Trader:
    def __init__(self, bal):
        self.balance = bal
        self.daily_profit = 0.0
        self.total_trades = 0
        self.log = []
    def pre_check(self, pa, pb, sa, da, sb, db):
        if pa+pb > HEDGE_TARGET: return False
        if sa>da*.95 or sb>db*.95: return False
        if 1.0-pa-pb-FEE_RATE <= 0.0001: return False
        if (pa*sa)+(pb*sb) > self.balance*BALANCE_USAGE_PCT: return False
        return True
    def dual_arb(self, asset, side, pa, pb, size):
        if not self.pre_check(pa, pb, size, size, size, size): return
        profit = (1.0-pa-pb-FEE_RATE)*(size*pa)
        self.balance += profit
        self.daily_profit += profit
        self.total_trades += 1
        self.log.append(f"✅ {asset} {side}: +${profit:.4f}")
    def binary(self, yes_p, no_p, yes_d, no_d):
        spend = min(self.balance*.3*BALANCE_USAGE_PCT, 3.0)
        size = spend/2/yes_p
        if size>yes_d*.95: size=yes_d*.95
        if size<.3: return
        if not self.pre_check(yes_p, no_p, size, yes_d, size, no_d): return
        profit = (1.0-yes_p-no_p-FEE_RATE)*(size*yes_p)
        if profit<=0: return
        self.balance += profit
        self.daily_profit += profit
        self.total_trades += 1
        self.log.append(f"📊 Binary: +${profit:.4f}")

trader = Trader(STARTING_BALANCE)

def run_burst(markets):
    updown = find_updown(markets)
    for asset, info in updown.items():
        up_p, up_d = get_best_ask(info["up_id"])
        down_p, down_d = get_best_ask(info["down_id"])
        if not up_p or not down_p: continue
        if up_p <= DUMP_THRESHOLD:
            spend = min(trader.balance*BALANCE_USAGE_PCT/3, MAX_POSITION_USDC/2)
            size = spend/up_p
            if size>up_d*.95: size=up_d*.95
            if size>=.3: trader.dual_arb(asset,"UP",up_p,down_p,size)
        if down_p <= DUMP_THRESHOLD:
            spend = min(trader.balance*BALANCE_USAGE_PCT/3, MAX_POSITION_USDC/2)
            size = spend/down_p
            if size>down_d*.95: size=down_d*.95
            if size>=.3: trader.dual_arb(asset,"DOWN",down_p,up_p,size)
    for m in random.sample(markets, min(100, len(markets))):
        tokens = m.get("clobTokenIds",[])
        if len(tokens)!=2: continue
        yes_p, yes_d = get_best_ask(tokens[0])
        no_p, no_d = get_best_ask(tokens[1])
        if not yes_p or not no_p: continue
        if (yes_p+no_p)<BINARY_THRESHOLD: trader.binary(yes_p,no_p,yes_d,no_d)

def bot_loop():
    while st.session_state.get("running", False):
        markets = fetch_markets()
        if markets:
            for i in range(3):
                run_burst(markets)
                if i<2: time.sleep(1.5)
        time.sleep(SCAN_INTERVAL_SEC)

st.set_page_config(page_title="Omega Max Profit", layout="wide")
st.title("🔥 Omega Max Profit Bot")
st.caption("100% Risk‑Free — Simulation Mode")

if "running" not in st.session_state:
    st.session_state.running = False

col1, col2, col3 = st.columns(3)
bal = col1.empty()
profit = col2.empty()
trades = col3.empty()

if st.button("▶️ Start Bot", use_container_width=True):
    st.session_state.running = True
    threading.Thread(target=bot_loop, daemon=True).start()
if st.button("⏹️ Stop Bot", use_container_width=True):
    st.session_state.running = False

log_area = st.empty()
while True:
    bal.metric("Virtual Balance", f"${trader.balance:.2f}")
    profit.metric("Daily Profit", f"${trader.daily_profit:.2f}")
    trades.metric("Total Trades", trader.total_trades)
    if trader.log:
        log_area.code("\n".join(trader.log[-10:]))
    time.sleep(2)
