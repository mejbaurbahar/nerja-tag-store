# AuraStore — E-Commerce Showcase with NerjaTag Neural Analytics

A modern, responsive e-commerce storefront showcasing automated behavioral analytics tracking powered by [Nerja AI](https://nerja.ai).

## 🚀 Live Demo
- **Live GitHub Pages URL**: [https://mejbaurbahar.github.io/nerja-tag-store/](https://mejbaurbahar.github.io/nerja-tag-store/)
- **Nerja AI Dashboard**: [https://nerja.ai/app/data-brain](https://nerja.ai/app/data-brain)

---

## 🎯 Features
- **Dynamic Product Catalog**: 6 premium tech gear and EDC products with responsive grid and category filtering.
- **Interactive Quick View**: Inspect product specs, triggering `view_item` events.
- **Cart Drawer**: Add/remove products, adjust quantities, calculate subtotal and shipping in real-time, triggering `add_to_cart`, `increase_quantity`, `decrease_quantity`, and `remove_from_cart`.
- **Checkout Modal**: Buyer details input (name, email, phone, shipping address), simulated sandbox payment, triggering `begin_checkout`, `email_captured`, and `phone_captured`.
- **Order Confirmation & Purchase**: Order ID generation, receipt summary, triggering `purchase` events.
- **Nerja Live Telemetry Monitor**: Embedded slide-out drawer providing real-time inspection of outgoing Nerja event payloads, latency, and HTTP 202 status codes.

---

## 📡 NerjaTag Integration

### Script Snippet
```html
<script async src="https://f5976ye542.execute-api.ap-south-1.amazonaws.com/t.js?key=nak_pk_live_OOrD&api=https://9pl1zg5yte.execute-api.ap-south-1.amazonaws.com"></script>
```

### Ingestion API
- **Endpoint**: `POST https://9pl1zg5yte.execute-api.ap-south-1.amazonaws.com/v1/events/batch`
- **Authentication**: `Bearer nak_sk_live_YERS...` / `Bearer nak_pk_live_OOrD...`
- **Status Response**: `HTTP 202 Accepted` -> `{"success": true, "accepted": 1, "duplicates": 0}`

---

## 🛠️ Tech Stack
- HTML5 & CSS3
- Tailwind CSS (via CDN)
- Lucide Icons
- Vanilla JavaScript (Async/Await Fetch API, Web Storage, Performance API)
- Hosted on GitHub Pages
