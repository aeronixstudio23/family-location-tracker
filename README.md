# Family Location Tracker — alag website (Muse ke bina)

Ek hi file (`index.html`) wali website. **Location sirf host ko dikhti hai** — family members ek dusre ki location nahi dekh sakte. Kisi ko **app, account ya login nahi chahiye**, aur page **sirf secret link se khulta hai**.

## Do link hote hain

| Link | Kiske liye | Kya hota hai |
|---|---|---|
| 👑 **Host link** (`#host=…`) | Sirf tumhare (host ke) liye | Sab family members ki location map + list me dikhti hai |
| 👨‍👩‍👧 **Member link** (`#join=…`) | Family members ke liye | Member apni location share karta hai; use kisi aur ki location **nahi** dikhti, sirf apni sharing ka status dikhta hai |

- **Host link kisi ko mat bhejo.** Jiske paas host link hoga, wo sabki location dekh sakega. Host link kho gaya to locations dekhne ka koi dusra tareeka nahi hai — use save karke rakho (jaise apne hi WhatsApp par bhejkar pin kar lo).
- Member link bhi sirf family ko bhejo — jiske paas hoga, wo apni location is room me bhej sakta hai (dekh kuch nahi sakta).

## Pehli baar setup

1. Website ko HTTPS par host karo (neeche dekho).
2. Browser me site ka address kholo aur aakhir me **`#setup`** jodo, jaise:
   `https://tumhara-username.github.io/family-tracker/#setup`
3. Page host link aur member link bana dega. Dono copy karke save kar lo.
4. Member link family ko bhej do. Tum apna host link kholkar sabki location dekho.

## Bina link page band rehta hai

- Sirf base address (jaise `https://tumhara-username.github.io/family-tracker/`) kholne par sirf "🔒 Yeh page sirf family link se khulta hai" dikhta hai — **koi map, koi list, koi form, koi data nahi.**
- Galat ya aadha link bhi band page hi dikhata hai.
- Base address kisi ko mil bhi jaye to usse host ke room tak koi access nahi milta — sirf secret host/member link hi kaam karte hain.
- Page par `noindex` laga hai, taaki search engine (Google) me ye list na ho.

## Family member kya karega

1. Member link kholega, apna naam likhega.
2. **12 / 24 / 48 ghante ya Custom (1–720 ghante)** choose karke "Location share karo" dabayega aur browser ki location permission **Allow** karega.
3. Uski location sirf host ko dikhegi. Wo kabhi bhi sharing **band** kar sakta hai, time **badha** sakta hai, aur time khatam hote hi sharing **apne aap band** ho jati hai.
4. Page band karke dobara kholne par, time bacha ho to sharing resume ho jati hai.

## Hosting (website online karna)

GPS location browser me sirf **HTTPS** site par milti hai. Koi server/database nahi chahiye, sirf ye ek file rakhni hai.

### GitHub Pages (free)

1. GitHub repository me `index.html` upload karo.
2. **Settings → Pages** me Branch `main` choose karke Save karo.
3. Site `https://tumhara-username.github.io/repo-naam/` par live ho jayegi. Phir `#setup` kholkar link banao.

Netlify / Vercel / Cloudflare Pages par bhi chalegi — bas HTTPS hona chahiye. File seedha kholne (`file://`) par location permission nahi milegi.

## Privacy kaise rakhi gayi hai

- Host ke paas ek **gupt chaabi (private key)** hai jo sirf host link ke `#` hisse me rehti hai. `#` ke baad wala hissa browser hosting server ko kabhi bhejta hi nahi.
- Member ki har location uske phone par hi **host ke liye encrypt** (ECDH + AES-GCM) hokar jaati hai. Sirf host ki chaabi use khol sakti hai.
- Locations ek public MQTT broker (HiveMQ, backup me EMQX) se jaati hain, lekin broker aur dusre members ko sirf **band (encrypted) data** dikhta hai — naam, location, kuch nahi.
- Isliye **link hi chaabi hai**: host link sirf apne paas, member link sirf family ko.
- Link galti se bahar chala jaye to `#setup` se naye link bana lo aur naya member link family ko bhejo; purana room phir kaam ka nahi rahega.

## Limits (dhyaan do)

- **Location sirf tab update hoti hai jab member ka page phone par khula ho.** Page band / phone lock hone par host ko last location dikhegi ("kitni der pehle" ke saath), live nahi. Bina app ke background tracking browser me nahi hoti.
- Internet chahiye; connection toote to page apne aap dobara connect karta hai aur status dikhata hai.
- Public broker free hai — kabhi slow ho sakta hai; page dusre broker par apne aap switch kar leta hai. Dhyaan rahe: host aur member dono ka page khula ho to location turant dikhti hai; member page band karke chala jaye to host ko uski last location tabhi dikhegi jab broker ne use save (retained) rakha ho.
- Accuracy phone ke GPS par hai; host ko "± meter" me dikhti hai.
- Ek baar me zyada se zyada **720 ghante (30 din)** share ho sakta hai.
