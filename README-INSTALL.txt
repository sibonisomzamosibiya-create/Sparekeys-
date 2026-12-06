SPAREKEYS 2.0 — AI screenshot scanner starter

WHAT IS INCLUDED
- Android-ready responsive PWA front end
- Screenshot upload (PNG/JPG/WEBP)
- Server-side AI vision analysis endpoint
- Device-local scan history
- No broker execution or broker password collection

REQUIRED BEFORE AI SCANNING WORKS
1. Deploy this Node.js project to a host that supports Node 20+ and HTTPS (for example Render, Railway, or another Node host).
2. Set the private environment variable OPENAI_API_KEY in the hosting dashboard. Never put this key in public/index.html or share it in chat.
3. Optionally set OPENAI_MODEL (default: gpt-5.4-mini).
4. Deploy and open the HTTPS site. The status next to the scan button should say AI SERVER CONNECTED.
5. On Android Chrome, menu ⋮ > Install app / Add to Home screen.

RUN LOCALLY
- Install Node.js 20+
- Run: npm install
- Copy .env.example to .env and set OPENAI_API_KEY securely
- Run: npm start
- Open http://localhost:3000

IMPORTANT LIMITATIONS
- This is a working integration scaffold, but it cannot perform AI analysis until a valid API key is added on the server and the app is deployed.
- API usage may incur charges under the API account.
- This app does not provide a secure user registration/login system. Scan history is stored only in the current browser/device. Do not treat a local profile as account security.
- The model reviews a static screenshot. It does not receive live quotes, spread, news, account balance, or broker data.
- AI can misread charts. It must not be treated as a guaranteed signal. WAIT is a valid outcome.
- No automatic trading, Exness connection, or trade execution is included.
- Use a demo account and verify levels independently.
