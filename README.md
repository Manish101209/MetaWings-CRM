# MetaWings CRM

MetaWings team ka internal CRM: sales calling (Keshav), clients / payments / kaam / kharcha (Arjun) aur admin dashboard (Manish).
Frontend plain HTML/CSS/JS hai (koi build nahi), backend ek Google Sheet ke andar Apps Script hai.

**Live app:** https://manish101209.github.io/MetaWings-CRM/ (GitHub Pages — `main` branch par push hote hi ~1 minute mein live).

**Data kahan save hota hai:** usi Google Sheet mein jiske andar `Code.gs` (Apps Script) laga hai. Uska link 2 jagah milta hai:
- `setup()` chalane par Execution log ki pehli line.
- App mein Admin (Manish) login → Dashboard ke upar **"Google Sheet"** button.

```
index.html              App shell (login, nav, bottom-sheet dialogs)
assets/app.css          Poora design (mobile-first, desktop par sidebar)
assets/app.js           Saara frontend logic
assets/config.js        Apps Script ka URL — sirf yahi file badalni padti hai
apps-script/Code.gs     Backend: Google Sheet ke Apps Script editor mein paste karna hai
dev/server.js           Local testing server (asli Code.gs ko fake Sheet par chalata hai)
manifest.webmanifest    Phone par "Add to Home screen" ke liye
```

---

## Pehli baar setup (nayi khaali Google Sheet)

1. https://sheets.new kholein → nayi Sheet ka naam rakhein, jaise **MetaWings CRM Data**.
2. Us Sheet mein **Extensions → Apps Script**. Wahan jo bhi likha hai (`function myFunction…`) hata kar `apps-script/Code.gs` ka poora code paste karein → **Save**. Project ka naam bhi rakh dein, jaise *MetaWings CRM*.
3. Upar function dropdown se **`setup`** chunein → **Run**.
   - Pehli baar Google permission maangega. "Google hasn't verified this app" dikhe to **Advanced → Go to MetaWings CRM (unsafe) → Allow** (ye aapka apna script hai, isliye aisa aata hai).
   - `setup()` saari tabs (Leads, Calls, Clients, Payments, Work_Logs, Expenses, Team) bana dega.
   - **Execution log** mein Sheet ka link aur Manish / Keshav / Arjun ke **random 6-digit PIN** dikhenge. Ye `Team` tab mein bhi hain. Note kar lein.
4. **Deploy → New deployment** → ⚙️ (Select type) → **Web app**:
   - Execute as: **Me**
   - Who has access: **Anyone**
   - **Deploy** → jo **Web app URL** (`…/exec` se khatam) mile, use copy karein.
5. `assets/config.js` mein `API_URL: ''` ki jagah ye URL daalein → commit → `main` par push. ~1 minute mein app live.

> "Who has access: Anyone" zaroori hai, warna app Sheet se baat nahi kar payega. Data phir bhi safe hai: bina sahi PIN ke koi data nahi milta.

## Baad mein `Code.gs` badla to

Naya code paste → Save → **Deploy → Manage deployments → (wahi deployment) Edit ✏️ → Version: New version → Deploy.**
Isse URL wahi rehta hai. "New deployment" banayenge to URL badal jayega aur `assets/config.js` bhi badalna padega.

> Frontend aur backend saath chalte hain. Agar dono badle hain to **pehle backend** (Apps Script) deploy karein, phir frontend `main` par push karein.

## Team aur PIN

`Team` tab ke columns: `Name | PIN | Role | Active`

| Role | Kya dikhta / kar sakta hai |
|---|---|
| `ADMIN` | Sab kuch: dashboard, leads, clients, kharcha, delete, CSV export |
| `SALES` | Sirf leads + call queue + call history. Paisa / clients nahi dikhte |
| `OPS` | Clients, payments, kaam ke updates, kharcha. Leads ki list nahi dikhti |

- PIN 6 digit ya usse lamba rakhein (4 digit ka PIN jaldi guess ho sakta hai).
- Naya member: `Team` tab mein nayi row (naam, PIN, role, `TRUE`).
- Kisi ko hatana ho to `Active` mein `No` likh dein — uska login turant band ho jata hai (chal raha session bhi).
- PIN sheet mein text ki tarah rakhein (`'012345`) taaki aage ka 0 na kate. Code waise bhi 0 wala case sambhal leta hai.

---

## Local par test karna

Node.js chahiye (koi `npm install` nahi). Repo folder mein teen tarah se chala sakte hain:

| Command | Kya hota hai |
|---|---|
| `node dev/server.js --fresh` | **Sab saaf.** Khaali CRM, koi lead / client / payment nahi. Sirf 3 team members. Shuru se testing ke liye yahi chalayein |
| `node dev/server.js --seed` | Sab saaf karke demo data (22 fake leads, 5 clients, payments, kharcha). Bhara hua dashboard dekhne ke liye |
| `node dev/server.js` | Jo data pichli baar tha wahi chalega (aapki testing beech mein band ho gayi thi to) |

Phir browser mein `http://localhost:8787` kholein. Local PIN:

| Naam | PIN | Role |
|---|---|---|
| Manish | 111111 | ADMIN |
| Keshav | 222222 | SALES |
| Arjun | 333333 | OPS |

Ye PIN sirf local testing ke liye hain, asli Sheet mein inka koi matlab nahi. Local data `dev/.data.json` mein save hota hai (git mein nahi jata). Server band karne ke liye terminal mein `Ctrl + C`.

### Shuru se testing (step by step)

`--fresh` se chalayein, phir ek hi lead ko shuru se end tak le jaayein. User badalne ke liye upar right mein logout (→) dabayein.

1. **Keshav (222222)** — neeche **Nayi lead** → business ka naam, apna ya koi test 10-digit number → save. Lead turant "Aaj ki calls" mein aa jayegi.
2. Wahi number dobara daal kar ek aur lead banane ki koshish karein → "Ye number pehle se hai" warning aani chahiye.
3. Lead par **Result** → "Call nahi utha / Busy" → save. Lead kal ki date par chali jayegi, aaj ki list se hat jayegi.
4. **Leads** tab → filter **Sab** → lead kholein → **Result** → **Deal done** → package, monthly fee, start date → "Deal done — Ops ko bhejo".
5. **Arjun (333333)** — "Aaj ka kaam" mein ye client **Naye handover** mein dikhega → **Setup** → kaam ka tareeka chunein (On-site chunenge to visit date aur location bhi poochega) → save. Setup button hat jayega.
6. Client par **Payment** → fee se kam amount daalein → "Baaki" mein bacha hua amount dikhega. Phir zyada amount daal kar dekhein → overpay warning aayegi, save karne par "Advance" dikhega.
7. Client par **Kaam** → aaj ka update likhein. Phir **Kharcha** tab → ek kharcha add karein.
8. **Manish (111111)** — Dashboard: collection, kharcha, net, dues, calls, deals sab upar ke steps se match hone chahiye. Period (Aaj / 7 din / Is mahine) badal kar dekhein.
9. Keshav se login karke dekhein ki payment / kharcha nahi dikhta, aur Arjun ko leads ki list nahi dikhti.
10. **Deal cancel ho jaye to:** Keshav se ek aur lead par Deal done karein → Arjun ke client card par **"Deal nahi hua? Keshav ko wapas bhejo"** dabayein (ye Setup / Edit form aur client detail ke neeche bhi hai) → reason likhein → bhejein. Client Arjun ki list se hat jayega. Keshav ki "Aaj ki calls" mein lead **"Ops ne wapas bheja"** aur reason ke saath aa jayegi, aur wo deal Keshav ke Deals count se hat jayegi.

Kuch galat lage to `--fresh` se dobara shuru kar sakte hain.

---

---

## Kya kya hai

- Lead edit / delete, payment / kaam / kharcha delete (galti sudharne ke liye; delete "soft" hai — Sheet mein `Deleted` mark hota hai, row nahi hat-ti).
- Har lead ki poori call history.
- Login yaad rehta hai (6 ghante tak koi activity na ho tab dobara PIN).
- Keshav ke liye "Aaj ki call queue" + call / WhatsApp button (WhatsApp mein ready message).
- Arjun ke liye "Aaj ka kaam": naye handover, aaj ke visits, dues, setup baaki.
- Client detail: payments, kaam ke updates, calls — tabs mein. Overpay par warning.
- Client **Edit**: package, monthly fee / deal amount, billing start-band date, kaam ka stage, visit, ads wallet — sab baad mein badal sakte hain.
- **Sales ko wapas bhejo:** deal cancel ho gayi ya galti se handover aa gaya to Arjun (ya Admin) reason ke saath client ko Sales ko wapas bhej sakte hain. Lead dobara call list mein (ya "Not interested" mein) chali jati hai, history mein reason dikhta hai, aur cancel deal Sales ke deals count mein nahi gini jati. Agar client ka payment entry ho chuka hai to wapas nahi bhej sakte — pehle Admin wo entry hataye.
- Admin: team performance table, top dues, activity feed, CSV export (Excel mein theek khulta hai, formula-injection se safe).
- Phone ka back button sheet band karta hai (app se bahar nahi jata), offline hone par message.
- Desktop par side menu, phone par neeche 4 tab.

---

## Settings jo badal sakte hain (`Code.gs` ke upar `CONFIG` mein)

- `SERVICES` — package ke naam aur monthly fee. Naam badlenge to purani leads mein purana naam hi rahega.
- `DAILY_CALL_TARGET` — Keshav ka roz ka call target (abhi 40).
- `SESSION_SECONDS`, `MAX_LOGIN_FAILS`, `LOCK_MINUTES` — login settings.
- `SOURCES`, `EXP_CATEGORIES`, `PAY_MODES`, `WORK_STAGES` — dropdown ki values.

Badlav ke baad har baar **Deploy → Manage deployments → Edit → New version** karna hai, warna purana code hi chalta rahega.

---

## Dhyan dene wali baatein

- Galat PIN ka lock poori team par lagta hai (kisi ek user par nahi). Koi bahar wala baar-baar galat PIN dale to 15 minute sab ke liye login ruk sakta hai. Chhoti team ke liye ye theek trade-off hai.
- Repo public hai. Free GitHub plan par private repo se GitHub Pages nahi chalta, isliye public rakhna theek hai: code mein koi PIN ya password nahi hai, sab PIN Google Sheet mein hain. API URL frontend mein dikhega hi, lekin bina sahi PIN ke koi data nahi milta.
- Har save ke baad app poora (role ke hisaab ka) data dobara laata hai. Sheet mein hazaaron rows hone par ye thoda slow ho sakta hai; tab purani calls / kharcha ko alag "Archive" sheet mein move kar dein.
- Naya version push karne ke baad phones par ek baar app refresh karein (GitHub Pages ~10 minute tak purana cache de sakta hai).
