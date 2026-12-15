# Tueely

**Websites, online ordering and in-store tools for independent restaurants and small shops.**

Tueely builds the software a small business needs to sell online and at the counter, then hosts it and keeps it running. Owners and staff use it every day; they never have to manage a server, a plugin or a developer.

[tueely.com](https://tueely.com) · [a@tueely.com](mailto:a@tueely.com) · [Discussions](https://github.com/orgs/tueely/discussions)

## What a business gets

| | What it does |
| --- | --- |
| **A website that's theirs** | Their own look, words and photos. The menu or price list, hours and notices come live from the database, so changes show up on the next page load. |
| **Online ordering** | Pickup and delivery, paid by card online or at collection. Customers don't need an account: they follow their order on a page that updates by itself. |
| **A screen for the store** | New orders arrive with a chime. Staff mark orders ready, switch items to sold out and keep an eye on stock and sales. |
| **Deliveries** | A phone view for the driver: what to take, directions, and a button to call or text the customer. |
| **Bookings and enquiries** | Table bookings, catering requests and contact messages go to the staff instead of an inbox nobody reads. |
| **A till and stock control** | For shops: an in-store till that takes barcodes, cash, mobile money and card, prints receipts and handles refunds and the end-of-day cash-up. Stock is shared with the website, so a sale at the counter changes what's online straight away. |
| **An admin anyone can use** | Owners change prices, photos, hours and text themselves, and choose what each member of staff can do. |

Every business gets the parts it needs, built around how it already works. A restaurant might take orders for pickup and delivery; a hardware shop might do most of its trade at the till and use the website for click-and-collect.

## How it works

- **One app per business.** Each business has its own app and database, on its own address (`name.tuee.ly` or its own domain). Customers, staff and the owner all use the same app, so everyone sees the same orders, prices and stock.
- **Fast everywhere.** Apps run on Cloudflare's network close to the customer, with pages rendered on the server so they load quickly on any phone.
- **Staff sign-in that suits the shop.** Google sign-in, an access code, or a personal 4-digit PIN at the till, with every change logged against the person who made it.
- **One login for clients.** [app.tueely.com](https://app.tueely.com) is where Tueely's clients sign in to the services we run for them.

**Stack:** React Router 7 on Cloudflare Workers, Cloudflare D1 (SQLite), Tailwind CSS and shadcn/ui, with Stripe for card payments.

## Open source deployment plan

Looking into creating a boiler-plate that each restaurant or business deployment will fork. The boiler-plates will be extremely customize-able and will have a complete walk-through on the process of taking a boiler-plate and customizing it. This boilerplate will be called t1. To start, it will have 4 dashboards (owner, admin, kitchen, driver); delivery toggle-able, types of admin with degrees of access to the public site/menu, kitchen and delivery infrastructure re-usable and location-distant driven. It can also be customized to business that aren't restaurants like laxmihari.

## Open source

[**laxmihari**](https://github.com/tueely/laxmihari), the shop, till and dashboard we built for Laxmi Hari, is open source under the MIT licence. Issues and pull requests are welcome; [good first issues](https://github.com/tueely/laxmihari/labels/good%20first%20issue) are a good place to start.

## Live

| Business | What it is | Site |
| --- | --- | --- |
| tueelyID: 0002 | Restaurant in Toronto: website and menu | Private |
| tueelyID: 0004 | Indian Restaurant in Toronto: website and menu | Private |
| tueelyID: 0005 | Indian Restaurant in Toronto: website and menu | Private |
| tueelyID: 0006 | Italian Restaurant in Toronto: table bookings | Private |
| tueelyID: 0009 | Grill Restaurant in Kenya: delivery | Private |
| Laxmi Hari | Electrical and hardware shop, Kenya: till, stock and click-and-collect | [laxmihari.tuee.ly](https://laxmihari.tuee.ly) |
| Petra Ave Market | Market in Toronto: pickup and delivery | [petra.tuee.ly](https://petra.tuee.ly) |
| Wanaag Restaurant | Somali restaurant in Toronto: ordering, delivery and table bookings | [wanaag.tuee.ly](https://wanaag.tuee.ly) |
| Khao Hakka | Restaurant in Toronto: website and menu | [khao.tuee.ly](https://khao.tuee.ly) |

## Work with us

Run a restaurant or a small shop and want this for your business? Email [a@tueely.com](mailto:a@tueely.com) or visit [tueely.com](https://tueely.com).
