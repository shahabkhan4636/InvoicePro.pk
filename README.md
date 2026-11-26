# 🧾 InvoicePro.pk — Free Invoice Generator for Freelancers

<div align="center">

![Status](https://img.shields.io/badge/status-live-22c55e?style=for-the-badge)
![No Dependencies](https://img.shields.io/badge/dependencies-zero-3b82f6?style=for-the-badge)
![Free](https://img.shields.io/badge/price-100%25%20free-8b5cf6?style=for-the-badge)

**Create a professional, print-ready invoice in under 60 seconds — free, private, no sign-up.**

[🚀 **Open Live App**](https://shahabkhan4636.github.io/InvoicePro.pk/)

</div>

---

## ✨ Why this exists

Freelancers in Pakistan lose hours fighting with Word templates — or pay for tools that watermark their invoices.
InvoicePro runs entirely in your browser: nothing is uploaded, nothing costs money, and the PDF is yours.

## 🚀 Features

- **Live A4 preview** — what you see is exactly what prints
- **Print / Save as PDF** in one click (no watermark, no watermark of any kind)
- **8 currencies** — PKR, USD, EUR, GBP, AED, SAR, INR, CAD
- **Unlimited line items** with instant per-line amounts
- **Discounts** as a percentage *or* a flat amount
- **Tax %, shipping, amount paid** → automatic balance due
- **Amount in words** using Pakistani lakh/crore numbering
- **Your logo** — upload once, stored in your browser only
- **Invoice history** — save, reopen, duplicate or delete up to 60 invoices
- **Auto-save** — close the tab, come back, your work is still there
- **Export / Import JSON** to back up or move an invoice
- **Auto-increment invoice numbers** (`INV-2026-0001`, `0002`, …)
- **Mobile friendly** and keyboard shortcuts (`Ctrl/⌘ + P`)
- **Zero dependencies** — one HTML file, works offline forever

## 🛠️ Tech

`HTML5` · `CSS3` (print stylesheet, `@page` A4) · `Vanilla JavaScript` · `localStorage` · `Intl.NumberFormat` · `FileReader`

No frameworks, no build step, no CDN. Total size ≈ 40 KB.

## 🔐 Privacy

Everything stays on your device. There is no server, no analytics, no tracking, and no account. Your client data never leaves your browser.

## 📦 Run locally

```bash
git clone https://github.com/shahabkhan4636/InvoicePro.pk.git
cd InvoicePro.pk
# just open index.html in your browser
```

## 🧪 Tested

Verified with 30 automated browser tests (Playwright): totals math, discount/tax combinations, currency switching, invoice history, reload persistence, XSS safety and print layout.

## 📫 Author

**Shahab Khan** — Software Engineering, Iqra University, Islamabad
[GitHub](https://github.com/shahabkhan4636) · [Portfolio](https://shahabkhan4636.github.io/Portfolio/)

<div align="center">© 2026 Shahab Khan — Made with ❤️ in Pakistan</div>
