# FitAI — AI Tabanlı Sanal Deneme Odası

Kullanıcıların kıyafetleri satın almadan önce kendi üzerlerinde görebilmelerini sağlayan yapay zeka destekli web platformu.

## Özellikler

- **Ürün girişi** — URL yapıştır (Trendyol, Zara, H&M…) veya fotoğraf yükle
- **Kullanıcı profili** — Boydan fotoğraf + boy/kilo bilgisi
- **AI try-on** — 8–12 saniyede kişiselleştirilmiş modelleme
- **DataLayer events** — `product_input_method`, `try_on_click`, `generation_success_rate`, `regenerate_click`
- **KVKK/GDPR uyumlu** — Fotoğraflar session sonunda silinir
- **Responsive** — Mobil öncelikli tasarım

## Kurulum

```bash
npm install
npm run dev
```

## Teknolojiler

- Next.js 15 (App Router)
- React 19
- TypeScript
- Tailwind CSS

## DataLayer Entegrasyonu

Tüm kullanıcı aksiyonları `window.dataLayer`'a push edilir:

```js
// Ürün giriş yöntemi
{ event: 'product_input_method', method: 'url' | 'upload' }

// Deneme butonu
{ event: 'try_on_click', input_method: '...', has_height: true, has_weight: true }

// AI başarı oranı
{ event: 'generation_success_rate', success: true }

// Yeniden deneme
{ event: 'regenerate_click' }
```

## Gerçek AI Entegrasyonu

Backend için [IDM-VTON](https://github.com/yisol/IDM-VTON) veya benzeri bir VTON API'si bağlanabilir. `components/VirtualTryOn.tsx` içindeki `handleTryOn` fonksiyonundaki `setTimeout` bloğunu API çağrısıyla değiştirin.
