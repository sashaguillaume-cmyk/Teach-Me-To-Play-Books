# 🚀 TEACH ME TO PLAY BOOKS — Site Launch Guide
## Domain: www.teachmetoplaybooks.co | Host: Netlify

---

## ⚡ QUICK START (30 minutes to live)

### STEP 1 — Deploy to Netlify (5 min)
1. Go to **https://netlify.com** → Sign up free (use your Google account)
2. Once inside, click **"Add new site"** → **"Deploy manually"**
3. Open your file manager and find this folder: `teachmetoplaybooks_co/`
4. **Drag the entire folder** into the Netlify deploy drop zone
5. ✅ Your site is live at a URL like `random-name-12345.netlify.app`

---

### STEP 2 — Connect GoDaddy Domain (15 min)

**IN NETLIFY:**
1. Go to **Site Settings** → **Domain management** → **Add custom domain**
2. Type: `teachmetoplaybooks.co` → Click **Verify**
3. Netlify will show you DNS values to add — keep this page open

**IN GODADDY:**
1. Log in to GoDaddy → **My Products** → Find `teachmetoplaybooks.co` → Click **DNS**
2. Delete any existing **A record** for `@` (Host)
3. Add these records:

| Type  | Host | Points To / Value       | TTL   |
|-------|------|-------------------------|-------|
| A     | @    | 75.2.60.5               | 1hr   |
| CNAME | www  | [your-site].netlify.app | 1hr   |

4. Click **Save**
5. DNS propagates in **15 minutes to 48 hours** (usually under 1 hour)

---

### STEP 3 — Enable Free HTTPS/SSL (2 min)
1. In Netlify → **Site Settings** → **Domain management** → scroll to **HTTPS**
2. Click **"Verify DNS configuration"**
3. Click **"Enable Let's Encrypt certificate"**
4. ✅ Your site is now at **https://www.teachmetoplaybooks.co** with a padlock!

---

### STEP 4 — Set Up Your Store with Snipcart (15 min)

Snipcart gives you a real shopping cart with no monthly fee under $500/month in sales.

1. Go to **https://snipcart.com** → Create free account
2. In Snipcart dashboard → **Account** → **API Keys** → Copy your **Public API Key**
3. Open `index.html` in a text editor
4. Find this line near the bottom:
   ```
   data-api-key="YOUR_SNIPCART_PUBLIC_KEY"
   ```
5. Replace `YOUR_SNIPCART_PUBLIC_KEY` with your actual key
6. Redeploy the site (drag folder to Netlify again)

**Connect Printful for automatic merch fulfillment:**
1. In Snipcart → **Integrations** → **Printful** → Connect account
2. Match your Snipcart product IDs to your Printful products
3. Orders automatically route to Printful for printing and shipping!

---

## ✏️ CUSTOMIZATION GUIDE

### Change Text & Content
Open `index.html` in any text editor (VS Code, Notepad++, TextEdit).
Use **Find & Replace** (Ctrl+H / Cmd+H) to update:

| Find This | Replace With |
|-----------|-------------|
| `YOUR_SNIPCART_PUBLIC_KEY` | Your Snipcart key |
| `ASIN-HERE` | Your Amazon product ASIN (found in your Amazon listing URL) |
| `@teachmetoplaybooks` | Your actual social media handle if different |
| `sasha.guillaume@gmail.com` | Your preferred contact email |
| `https://teachmetoplaybooks.co/index.html` | Your live site URL (update all data-item-url) |

### Add Your Author Photo
1. Add your photo file to the `teachmetoplaybooks_co/images/` folder (create this folder)
2. In `index.html`, find `<!-- CUSTOMIZATION: Replace emoji with actual photo:`
3. Replace the emoji div with: `<img src="images/your-photo.jpg" alt="Sasha Guillaume" style="width:100%;height:100%;object-fit:cover;border-radius:50%;">`

### Add Real Book Cover Image
1. Add your book cover JPG to `images/baseball-cover.jpg`
2. Find `.book-cover` in the HTML and replace the CSS book with: `<img src="images/baseball-cover.jpg" alt="Teach Me To Play Baseball" style="width:100%;border-radius:5px 18px 18px 5px;">`

### Update Book Prices
Find `data-item-price=` throughout `index.html` to update all prices.

### Add More Products
Copy any existing product card block in the Shop section and update:
- `data-item-id` (unique ID, no spaces)
- `data-item-name` (display name)
- `data-item-price` (decimal, e.g., "19.99")
- `data-item-description`
- Product emoji and text in the card

### Change Brand Colors
At the top of the `<style>` section, find `:root {` and update:
- `--navy: #1B3A6B` — Main navy blue
- `--gold: #E8A820` — Gold accent
- `--rust: #C85C38` — Rust/red accent

---

## 📧 NEWSLETTER FORMS

Netlify automatically captures your newsletter form submissions — no setup needed!

**To view submissions:**
1. Log in to Netlify → Your site → **Forms** tab
2. See all email signups with timestamps

**To connect Mailchimp:**
1. In Netlify → **Integrations** → **Mailchimp**
2. OR use **Zapier**: Trigger = "New Netlify Form Submission" → Action = "Add to Mailchimp List"

---

## 🎬 ADDING ANIMATED SHORTS

When your YouTube videos are ready:

1. Upload to YouTube
2. Find the video ID (the part after `watch?v=` in the URL)
3. In `index.html`, replace the `.coming-soon-video` div with:

```html
<div class="video-card">
  <div class="video-thumb" onclick="window.open('https://youtube.com/watch?v=VIDEO_ID','_blank')">
    <img src="https://img.youtube.com/vi/VIDEO_ID/maxresdefault.jpg" alt="Episode 1" style="width:100%;height:100%;object-fit:cover;">
    <div class="video-play">▶</div>
    <div class="video-duration">1:12</div>
    <div class="video-ep">Episode 1</div>
  </div>
  <div class="video-info">
    <div class="video-title">How to Throw a Baseball</div>
    <div class="video-desc">Ayden teaches Ethan the grip and throwing motion in this fun animated short.</div>
  </div>
</div>
```

---

## 🔧 UPDATING THE SITE

**After any changes to index.html:**
1. Go to Netlify → Your site → **Deploys** tab
2. Drag your updated `teachmetoplaybooks_co/` folder to the deploy zone
3. New version goes live in ~10 seconds

---

## 💡 FUTURE UPGRADES

| Feature | Tool | Est. Cost |
|---------|------|-----------|
| Blog / news posts | Netlify CMS (free) | Free |
| Animated shorts page | Add /videos.html | Free |
| Merch print-on-demand | Printful + Snipcart | % of sales |
| Email marketing | Mailchimp (free tier) | Free |
| Analytics dashboard | Google Analytics 4 | Free |
| Live chat widget | Tidio | Free tier |
| Booking / school orders | Calendly | Free tier |

---

## 🆘 NEED HELP?

- **Netlify Support:** https://answers.netlify.com
- **Snipcart Docs:** https://docs.snipcart.com
- **GoDaddy DNS Help:** https://www.godaddy.com/help/manage-dns-680
- **Email:** sasha.guillaume@gmail.com

---

*Built for Teach Me To Play Books by SG Macro, LLC | www.teachmetoplaybooks.co*
