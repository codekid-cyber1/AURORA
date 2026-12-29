# AURORA

A one-page store for a sample homeware brand. Shoppers order on WhatsApp, and the owner manages products from a built-in admin panel.

> AURORA is a sample brand, and the products and prices are examples.

## Features

- Product grid with category filters and prices in naira
- A WhatsApp order button on every product, with the name, price and product ID filled in
- An admin panel at `/admin` to add, edit and delete products, and mark them in or out of stock
- Store settings for the name, headline and WhatsApp number
- Eight sample products, added automatically when the database is empty

## Built with

Next.js, React, TypeScript, Tailwind CSS and Supabase. The project was started from a Google AI Studio template.

## Run it on your computer

You need Node.js 22 or newer.

```bash
git clone https://github.com/codekid-cyber1/AURORA.git
cd AURORA
npm install
npm run dev
```

Open http://localhost:3000. Without a database, the sample products show and admin changes are not kept.

To run the tests:

```bash
npx tsx --test lib/store-logic.test.ts
```

## Settings

Copy `.env.example` to `.env.local` and fill in what you need:

| Name | What it is for |
|---|---|
| `NEXT_PUBLIC_WHATSAPP_NUMBER` | The number that receives orders, digits only |
| `NEXT_PUBLIC_ADMIN_PIN` | The PIN that opens the admin panel |
| `NEXT_PUBLIC_SUPABASE_URL` | Your Supabase project address |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Your Supabase public key |

The database needs two tables:

- `products`: `id`, `name`, `price`, `category`, `image_url`, `description`, `in_stock`, `created_at`
- `store_settings`: `id`, `store_name`, `hero_headline`, `hero_subtext`, `whatsapp_number`

## Security

This is a demo. The admin PIN is checked in the browser, so it does not truly protect the store. Before using this for a real shop, replace the PIN with Supabase Auth and allow only the owner to change the tables.

## Where things are

| Path | What it holds |
|---|---|
| `components/StorefrontView.tsx` | The store page |
| `components/AdminDrawer.tsx` | The admin panel |
| `lib/store-logic.ts` | Sample products, prices and WhatsApp messages |
| `lib/storage-service.ts` | Saving and loading from Supabase |

## Author

Built by [Abdulmujeeb Awodi](https://codekid-dev.vercel.app).
