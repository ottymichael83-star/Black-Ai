
cat > setup.sh <<'INSTALLER'
#!/data/data/com.termux/files/usr/bin/bash
set -e

mkdir -p public netlify/functions

cat > netlify.toml <<'EOF'
[build]
  publish = "public"
  functions = "netlify/functions"

[functions]
  node_bundler = "esbuild"
EOF

cat > package.json <<'EOF'
{
  "name": "max-ai-market-intelligence",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "deploy": "netlify deploy --prod"
  }
}
EOF

cat > netlify/functions/scan.mjs <<'EOF'
const headers = {
  "Content-Type": "application/json",
  "Cache-Control": "no-store"
};

function response(statusCode, data) {
  return { statusCode, headers, body: JSON.stringify(data) };
}

function ema(values, period) {
  if (values.length < period) return null;
  const k = 2 / (period + 1);
  let result = values.slice(0, period).reduce((a,b)=>a+b,0)/period;
  for (let i=period; i<values.length; i++) {
    result = values[i] * k + result * (1-k);
  }
  return result;
}

function rsi(values, period=14) {
  if (values.length <= period) return null;
  let gains=0, losses=0;
  for (let i=values.length-period; i<values.length; i++) {
    const change=values[i]-values[i-1];
    if(change>0) gains+=change;
    else losses-=change;
  }
  if(losses===0) return 100;
  return 100-(100/(1+gains/losses));
}

function analyse(candles) {
  const closes=candles.map(c=>Number(c.close));
  const highs=candles.map(c=>Number(c.high));
  const lows=candles.map(c=>Number(c.low));
  const last=closes.at(-1);
  const previous=closes.at(-2);
  const e20=ema(closes,20);
  const e50=ema(closes,50);
  const e12=ema(closes,12);
  const e26=ema(closes,26);
  const macd=e12!==null && e26!==null ? e12-e26 : null;
  const signalLine=ema(
    closes.slice(-40).map((_,i)=> {
      const part=closes.slice(0,closes.length-39+i);
      return ema(part,12)-ema(part,26);
    }).filter(Number.isFinite),9
  );
  const r=rsi(closes);
  let atr=0;
  const start=Math.max(1,candles.length-14);
  for(let i=start;i<candles.length;i++){
    atr+=Math.max(
      highs[i]-lows[i],
      Math.abs(highs[i]-closes[i-1]),
      Math.abs(lows[i]-closes[i-1])
    );
  }
  atr/=Math.max(1,candles.length-start);

  let score=0;
  if(e20!==null && e50!==null) {
    if(last>e20 && e20>e50) score+=1;
    if(last<e20 && e20<e50) score-=1;
  }
  if(r!==null) {
    if(r>55 && r<75) score+=1;
    if(r<45 && r>25) score-=1;
  }
  if(macd!==null && macd>0) score+=1;
  if(macd!==null && macd<0) score-=1;
  if(last>previous) score+=0.25;
  if(last<previous) score-=0.25;

  const support=Math.min(...lows.slice(-30));
  const resistance=Math.max(...highs.slice(-30));

  return {
    price:last,
    ema20:e20,
    ema50:e50,
    rsi:r,
    macd,
    atr,
    support,
    resistance,
    score,
    bias: score>=1.5 ? "BULLISH" : score<=-1.5 ? "BEARISH" : "NEUTRAL"
  };
}

export default async (req) => {
  try {
    const key=process.env.TWELVE_DATA_API_KEY;
    if(!key) return response(503,{
      error:"Live data is not configured. Add TWELVE_DATA_API_KEY in Netlify environment variables."
    });

    const url=new URL(req.url);
    const symbol=(url.searchParams.get("symbol")||"XAU/USD").toUpperCase();
    const allowed=[
      "XAU/USD","EUR/USD","GBP/USD","USD/JPY",
      "BTC/USD","ETH/USD","SOL/USD",
      "AAPL","TSLA","MSFT","NVDA",
      "SPY","QQQ"
    ];
    if(!allowed.includes(symbol)) return response(400,{error:"Unsupported symbol."});

    const intervals=["15min","1h","4h"];
    const results=await Promise.all(intervals.map(async interval=>{
      const endpoint=new URL("https://api.twelvedata.com/time_series");
      endpoint.searchParams.set("symbol",symbol);
      endpoint.searchParams.set("interval",interval);
      endpoint.searchParams.set("outputsize","120");
      endpoint.searchParams.set("apikey",key);
      const res=await fetch(endpoint);
      const data=await res.json();
      if(!res.ok || data.status==="error" || !data.values) {
        throw new Error(data.message || "Market data provider did not return candles.");
      }
      const candles=data.values.reverse().map(c=>({
        time:Math.floor(new Date(c.datetime).getTime()/1000),
        datetime:c.datetime,
        open:Number(c.open),
        high:Number(c.high),
        low:Number(c.low),
        close:Number(c.close),
        volume:Number(c.volume||0)
      })).filter(c=>Number.isFinite(c.time)&&Number.isFinite(c.close));
      if(candles.length<60) throw new Error("Not enough candles for reliable analysis on "+interval);
      return {interval,candles,analysis:analyse(candles)};
    }));

    const total=results.reduce((sum,r)=>sum+r.analysis.score,0);
    const signal=total>=4 ? "BUY" : total<=-4 ? "SELL" : "WAIT";
    const latest=results[0].candles.at(-1);
    const now=Date.now();
    const candleAge=now-latest.time*1000;
    const stale=candleAge>36*60*60*1000;

    return response(200,{
      symbol,
      signal: stale ? "WAIT" : signal,
      label: stale ? "DATA MAY BE STALE" : "LIVE DATA ANALYSIS",
      evidenceScore:Math.round(Math.abs(total)*10)/10,
      updatedAt:latest.datetime,
      stale,
      timeframes:results.map(r=>({
        interval:r.interval,
        bias:r.analysis.bias,
        score:r.analysis.score,
        price:r.analysis.price,
        rsi:r.analysis.rsi,
        ema20:r.analysis.ema20,
        ema50:r.analysis.ema50,
        macd:r.analysis.macd,
        atr:r.analysis.atr,
        support:r.analysis.support,
        resistance:r.analysis.resistance
      })),
      candles:results[0].candles,
      explanation:"This is a rules-based technical analysis of returned market candles. It is not a guaranteed prediction or a probability of profit."
    });
  } catch(error) {
    return response(502,{
      error:error.message || "Unable to retrieve live market data. Try again later."
    });
  }
};
EOF

cat > public/index.html <<'EOF'
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>MAX AI | Market Intelligence</title>
<script src="https://unpkg.com/lightweight-charts@4.2.2/dist/lightweight-charts.standalone.production.js"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#07090d;color:#e8e8e8;font-family:Arial,sans-serif}
header{padding:20px;background:#0c1017;border-bottom:1px solid #292318}
h1{color:#d9ad48;margin:0;font-size:25px}
small,.muted{color:#9299a5}
main{max-width:1100px;margin:auto;padding:15px}
.panel{background:#10151e;border:1px solid #272b32;border-radius:12px;padding:16px;margin-bottom:14px}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
select,button{background:#171e29;color:white;border:1px solid #3a414c;padding:12px;border-radius:8px}
button{background:#b58a30;color:#080808;font-weight:bold;border:0}
button:disabled{opacity:.5}
#chart{height:340px;width:100%}
.signal{font-size:30px;font-weight:bold;color:#e3bd62}
.green{color:#24cf91}.red{color:#ff626c}.gold{color:#e3bd62}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(145px,1fr));gap:10px}
.metric{background:#0b1017;padding:12px;border-radius:8px}
.metric b{display:block;margin-top:8px;font-size:18px;overflow-wrap:anywhere}
table{width:100%;border-collapse:collapse}
td,th{padding:10px;border-bottom:1px solid #272b32;text-align:left}
#message{color:#f0bd62;white-space:pre-wrap}
input{padding:10px;width:90px;background:#090d13;color:white;border:1px solid #444;border-radius:6px}
</style>
</head>
<body>
<header>
<h1>MAX AI</h1>
<small>UNIVERSAL MARKET INTELLIGENCE · LIVE DATA ANALYSIS</small>
</header>
<main>
<div class="panel">
<div class="row">
<select id="symbol">
<option>XAU/USD</option><option>EUR/USD</option><option>GBP/USD</option>
<option>USD/JPY</option><option>BTC/USD</option><option>ETH/USD</option>
<option>SOL/USD</option><option>AAPL</option><option>TSLA</option>
<option>MSFT</option><option>NVDA</option><option>SPY</option><option>QQQ</option>
</select>
<button id="scan" onclick="scan()">SCAN LIVE MARKET</button>
</div>
<p id="message">Connect your Twelve Data key in Netlify to begin live analysis.</p>
</div>

<div class="panel">
<small>MARKET SIGNAL</small>
<div id="signal" class="signal">WAITING</div>
<div id="updated" class="muted">No live scan yet</div>
<p id="explanation" class="muted">Signals are educational analysis, not guarantees.</p>
</div>

<div class="panel">
<h3>LIVE CANDLESTICK CHART · 15 MINUTES</h3>
<div id="chart"></div>
</div>

<div class="panel">
<h3>TECHNICAL INDICATORS</h3>
<div class="grid" id="metrics">
<div class="metric">Price<b>--</b></div>
<div class="metric">RSI<b>--</b></div>
<div class="metric">EMA 20<b>--</b></div>
<div class="metric">EMA 50<b>--</b></div>
<div class="metric">Support<b>--</b></div>
<div class="metric">Resistance<b>--</b></div>
</div>
</div>

<div class="panel">
<h3>TIMEFRAME CONFIRMATION</h3>
<table>
<thead><tr><th>Timeframe</th><th>Bias</th><th>Score</th></tr></thead>
<tbody id="timeframes"><tr><td colspan="3">Waiting for scan</td></tr></tbody>
</table>
</div>

<div class="panel">
<h3>DEMO ACCOUNT · VIRTUAL ONLY</h3>
<p class="muted">This simulator does not place real orders or connect to a broker.</p>
<p>Virtual balance: <b class="gold" id="balance">$10,000.00</b></p>
<div class="row">
<input id="amount" type="number" min="1" value="100">
<button onclick="demoTrade()">RECORD DEMO TRADE</button>
<button onclick="resetDemo()">RESET DEMO</button>
</div>
<p id="demoMessage" class="muted">Demo trades are practice records only.</p>
</div>

<div class="panel">
<h3>RECENT SCANS</h3>
<div id="history" class="muted">No scans recorded.</div>
</div>

<div class="panel">
<h3>IMPORTANT</h3>
<p class="muted">MAX AI uses technical rules on live provider data. BUY and SELL are analytical labels, not guarantees. Evidence scores are not win probabilities. Data can be delayed, incomplete or incorrect. Use the demo area for learning; this app does not execute trades.</p>
</div>
</main>
<script>
let chart,series,lastResult=null;
let balance=10000;
let history=[];
function initChart(){
 const el=document.getElementById("chart");
 chart=LightweightCharts.createChart(el,{
  width:el.clientWidth,height:340,
  layout:{background:{color:"#10151e"},textColor:"#c4c9d2"},
  grid:{vertLines:{color:"#202631"},horzLines:{color:"#202631"}},
  timeScale:{timeVisible:true,secondsVisible:false},
  rightPriceScale:{borderColor:"#343b47"}
 });
 series=chart.addCandlestickSeries({
  upColor:"#16b981",downColor:"#ef5350",
  borderUpColor:"#16b981",borderDownColor:"#ef5350",
  wickUpColor:"#16b981",wickDownColor:"#ef5350"
 });
 window.addEventListener("resize",()=>chart.applyOptions({width:el.clientWidth}));
}
function fmt(n){
 return n==null||!Number.isFinite(Number(n))?"--":Number(n).toFixed(4);
}
async function scan(){
 const button=document.getElementById("scan");
 button.disabled=true;
 document.getElementById("message").textContent="Requesting actual market candles...";
 document.getElementById("signal").textContent="ANALYSING";
 try{
  const symbol=document.getElementById("symbol").value;
  const res=await fetch("/.netlify/functions/scan?symbol="+encodeURIComponent(symbol));
  const data=await res.json();
  if(!res.ok) throw new Error(data.error||"Live scan failed.");
  lastResult=data;
  series.setData(data.candles.map(c=>({
   time:c.time,open:c.open,high:c.high,low:c.low,close:c.close
  })));
  chart.timeScale().fitContent();
  const sig=document.getElementById("signal");
  sig.textContent=data.signal;
  sig.className="signal "+(data.signal==="BUY"?"green":data.signal==="SELL"?"red":"gold");
  document.getElementById("updated").textContent=
   "Symbol: "+data.symbol+" · Last candle: "+data.updatedAt+" · "+data.label;
  document.getElementById("explanation").textContent=data.explanation+
   " Evidence score: "+data.evidenceScore+" (not a win probability).";
  const a=data.timeframes[0];
  document.getElementById("metrics").innerHTML=[
   ["Price",a.price],["RSI",a.rsi],["EMA 20",a.ema20],
   ["EMA 50",a.ema50],["Support",a.support],["Resistance",a.resistance]
  ].map(x=>'<div class="metric">'+x[0]+'<b>'+fmt(x[1])+'</b></div>').join("");
  document.getElementById("timeframes").innerHTML=data.timeframes.map(t=>
   "<tr><td>"+t.interval+"</td><td>"+t.bias+"</td><td>"+t.score+"</td></tr>"
  ).join("");
  document.getElementById("message").textContent="Live market analysis received successfully.";
  history.unshift(symbol+" · "+data.signal+" · "+data.updatedAt);
  history=history.slice(0,8);
  document.getElementById("history").innerHTML=history.map(x=>"<p>"+x+"</p>").join("");
 }catch(e){
  document.getElementById("signal").textContent="NO SIGNAL";
  document.getElementById("message").textContent="LIVE DATA ERROR: "+e.message+
   "\nNo fake signal has been generated. Check your API key, network and provider limits.";
 }finally{button.disabled=false;}
}
function demoTrade(){
 const amount=Number(document.getElementById("amount").value);
 if(!Number.isFinite(amount)||amount<=0||amount>balance){
  document.getElementById("demoMessage").textContent="Enter a valid amount within your virtual balance.";
  return;
 }
 balance-=amount;
 document.getElementById("balance").textContent="$"+balance.toFixed(2);
 document.getElementById("demoMessage").textContent=
  "Virtual practice amount recorded: $"+amount.toFixed(2)+". No real order was placed.";
}
function resetDemo(){
 balance=10000;
 document.getElementById("balance").textContent="$10,000.00";
 document.getElementById("demoMessage").textContent="Virtual balance reset.";
}
initChart();
</script>
</body>
</html>
EOF

echo ""
echo "MAX AI files created successfully."
echo "Next: log in to Netlify."
INSTALLER

bash setup.sh
