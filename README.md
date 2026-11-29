# KaamMitra — JavaScript Cloud Marketplace Starter

यह एक **deploy-ready starter project** है, लेकिन अभी live/hosted नहीं है। इसे अपने Supabase project से जोड़ना और Cloudflare Pages पर deploy करना होगा।

## इसमें अभी क्या काम करता है
- Responsive website (mobile + desktop)
- Supabase email/password registration और login
- Customer / Provider profiles (signup के बाद सभी नए users customer बनते हैं; provider role admin द्वारा बदलना होगा)
- Public service listing, category और district search
- Provider द्वारा अपनी service listing जोड़ना
- Customer द्वारा booking request भेजना
- Booking participants के लिए database access policies
- Booking/message के लिए database tables और RLS policies

## अभी क्या पूरा नहीं है
- Provider verification और पूर्ण Admin Dashboard
- Booking accept/reject UI
- Real-time chat UI / push notifications
- Payment gateway integration
- SMS OTP, maps/GPS, document upload
- Production security review, legal/privacy pages, customer support
इन्हें अलग-अलग चरण में जोड़ा जाना चाहिए। Payment credentials या service-role key कभी frontend में न डालें।

## Step 1 — Supabase project (guardian की मदद से)
1. https://supabase.com पर account/project बनाएं।
2. Project region चुनें जो users के लिए उपयुक्त हो।
3. Dashboard > SQL Editor खोलें।
4. `supabase_schema.sql` की पूरी सामग्री paste करके Run करें।
5. Authentication > Providers में Email enable रखें।
6. Authentication > URL Configuration में बाद में अपनी deployed site URL और redirect URL add करें।
7. Project Settings > API से Project URL और `anon` / publishable public key लें।

## Step 2 — config.js
`config.js` खोलें और:
- `SUPABASE_URL` में अपना Project URL डालें।
- `SUPABASE_ANON_KEY` में केवल anon/public key डालें।
**service_role / secret key कभी न डालें।**

## Step 3 — Provider role
सुरक्षा के लिए public signup किसी को provider या admin नहीं बनाता। पहले user को email signup करने दें। फिर Supabase Dashboard > Table Editor > profiles में उस user की row का `role` `provider` करें। Admin role केवल भरोसेमंद owner account को दें। यह काम project owner/guardian करे।

## Step 4 — Cloudflare Pages पर public hosting
1. https://dash.cloudflare.com खोलें और account बनाएं (ज़रूरत हो तो guardian की मदद लें)।
2. Workers & Pages > Create > Pages > Direct Upload चुनें।
3. इस project folder की सभी files upload करें (`index.html`, `styles.css`, `app.js`, `config.js`)।
4. Deploy के बाद Cloudflare एक `pages.dev` URL देगा।
5. Supabase Authentication > URL Configuration में उस URL को Site URL और Redirect URL में जोड़ें।
6. Website खोलकर test करें: register, email verification, login, provider service publish, customer booking।

## Mobile setup
Android पर ZIP extract करने के लिए Files app इस्तेमाल करें। Code edit करने के लिए कोई भरोसेमंद text/code editor इस्तेमाल करें। Cloudflare dashboard में extracted project files upload करें। अगर Direct Upload mobile browser में ठीक से न चले, Chrome में Desktop site mode आजमाएं या कंप्यूटर/विश्वसनीय अभिभावक की मदद लें।

## Important
- यह project chat से अपने-आप deploy नहीं हुआ है।
- कोई public URL तब तक नहीं बना जब तक Cloudflare पर deploy न करें।
- Supabase free plan की quotas/limits बदल सकती हैं; current pricing और limits dashboard पर देखें।
- असली users लेने से पहले privacy policy, terms, provider checks, abuse reporting, backups और security review जोड़ें।
- User से password, OTP या secret keys किसी के साथ share न करें।
