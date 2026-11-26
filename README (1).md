# PoolOrder 🛵

**Order Together. Save Together.**

PoolOrder is a hostel food-order pooling app. Students in the same hostel block join a shared order from one restaurant, split the delivery fee, and unlock **free delivery** once the pool crosses the restaurant's threshold.

> Built as a single-file front-end prototype (HTML + CSS + vanilla JavaScript). Data is mocked in the browser and is meant to be swapped for a backend such as Supabase later.

---

## 🎟️ GrowthX Off Campus

- **Programme:** GrowthX Off Campus (in association with AWS)
- **My Off Campus code:** `GYDAYD`
- **Task:** Show your GitHub – public repo of a project I've built, with my Off Campus code in the README

---

## 📅 Off Campus Events & Activities Information

Tasks and rewards on the GrowthX Off Campus page (points shown on the page):

| Activity | Points | What to do |
|---|---|---|
| Post a 60-second video | +80 | Post a 60-second video of what you're building on LinkedIn, X or Instagram, tagging GrowthX and AWS Developers |
| Show your GitHub | +60 | Share a public repo of a project you've built, with your Off Campus code in its README |
| Make an open-source contribution | +60 | Get a pull request merged into someone else's public project, then share the link |
| Refer your friends | +50 | Points for every friend who applies with your link or code, once AWS confirms their alias, for up to 50 friends |
| Quick wins | e.g. +40 | Short tasks that take about a minute each |

**Referral details**

- Friends apply using your referral link or your code (`GYDAYD`).
- Points are given once AWS confirms the friend's alias.
- A friend who applied without your link can add the code on the Off Campus page within 3 days.
- Referring more than 50 friends is noted, and those friends count towards the **AirPods lucky draw**.
- Some submissions are reviewed by the GrowthX team (usually within a day) before points are added.

---

## ✨ Features

- **Live pools** in your hostel block, with search, veg-only filter and sorting (ending soon, most members, closest to free delivery)
- **Create a pool** – pick restaurant, time slot, block, max members and a note
- **Join and build your cart** from each restaurant's menu (veg / non-veg markers)
- **Free-delivery progress bar** showing how much more is needed
- **Delivery charge splitter** – fee divided equally across members, ₹0 when the threshold is met
- **Invite friends** by link copy or WhatsApp
- **Pool chat** for each pool
- **Lock pool & place order** (creator only), final split bill and mock UPI payment
- **Savings dashboard** – total saved, past orders, and top savers leaderboard
- Light and dark theme support, responsive layout, confetti 🎉

## 🍽️ Restaurants in the demo

Biryani House, Momos Point, Domino's Koramangala, Chai Point – each with its own menu, delivery fee and free-delivery threshold.

## 🧰 Tech stack

- HTML5, CSS3 (CSS variables, grid, flexbox)
- Vanilla JavaScript (hash-based routing, no frameworks, no build step)
- Google Fonts: Plus Jakarta Sans

## 🚀 Run it locally

1. Clone the repo
   ```bash
   git clone https://github.com/<your-username>/PoolOrder.git
   cd PoolOrder
   ```
2. Open `index.html` in any browser. No install needed.

## 🌐 Deploy with GitHub Pages

1. Go to **Settings → Pages**
2. Under **Source**, choose the `main` branch and `/ (root)`
3. Save – your app will be live at `https://<your-username>.github.io/PoolOrder/`

## 🗺️ Roadmap

- Real backend (Supabase) with authentication
- Real-time pool updates and chat
- Real UPI / payment integration
- Restaurant menus from a live source

## 📄 License

MIT – see [LICENSE](LICENSE).
