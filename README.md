# AYUSH AI BOT v2

## Chalane ka tarika
1. Node.js 18+ install karein.
2. Folder me terminal khol ke: `node server.js` (npm install ki zarurat nahi)
3. Browser me: http://localhost:3000  (HTML file ko direct double-click na karein)

## Structure
- server.js: API, activation key check, page serve
- src/: data (Twelve Data), indicators, patterns, strategies
- public/index.html: aapki original file (unchanged)
- public/bridge.js: UI ko backend se jodta hai
- .env: API key aur key hash (kisi ko share / GitHub par upload na karein)

## Sach baatein
- Koi bhi strategy profit guarantee nahi karti. Pehle demo account par test karein.
- Win rate = pichhle candles par next-candle backtest. 20 se kam trades ho to "—". 80% payout par break-even ~55.6% hai.
- OTC price broker banata hai; Twelve Data me nahi hota. OTC result sirf reference hai.
- Twelve Data me 1 minute se chhota data nahi. Free plan: lagbhag 8 request/minute, 800/day.
- Kuch symbols (oil, exotics) paid plan maang sakte hain.
- Sentiment candles se nikalta hai, news se nahi.
- Server restart par dobara unlock karna hoga. Public hosting ke liye HTTPS lagayein.
