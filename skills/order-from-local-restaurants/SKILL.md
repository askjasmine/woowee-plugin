---
name: order-from-local-restaurants
description: Find local restaurants on WOOWEE by cuisine, dish, price and city, answer questions about them, show their live photo menu and build an order the guest pays for on the restaurant's own website. Use when someone wants food, a restaurant, takeout, delivery or catering, or asks about a WOOWEE restaurant.
---

# Ordering from local restaurants with WOOWEE

WOOWEE runs the websites and online ordering of local, independent restaurants. These steps help a guest go from "I'm hungry" to a ready-to-pay order.

## 1. Find the restaurant

- Ask what they're craving, where they are (city) and their budget, unless they already said.
- Call `search_restaurants` with the craving as `query` (a cuisine or a dish, such as "pho" or "vietnamese"), the `city`, and `max_price` when they gave a budget per dish.
- Show each match with its price level and the dishes that matched. Let the guest pick. Never pick for them when there's more than one.
- If the guest names a restaurant, search for that name.

## 2. Answer questions

- Call `get_restaurant` for hours, closures, address, phone, delivery, catering rules, the About page, open jobs and the restaurant's own Q&A.
- Answer only from what WOOWEE returns. If it doesn't say, tell the guest to call the restaurant, and give its phone number.
- Paying, gift cards, booking a table and applying for jobs happen on the restaurant's website. Point the guest there.

## 3. Show the menu

- Call `get_menu`. Apps that show MCP Apps display it as photo cards with a cart, so don't repeat the dishes in text.
- Use `search` or `category` to narrow a long menu when the guest asks for something specific.
- Prices are before tax, in the restaurant's currency.
- If the menu says online ordering is off or the restaurant is closed, say so and say when it opens. Don't build an order.

## 4. Build the order

- Use only dishes, styles (sizes) and add-ons that `get_menu` returned, with their ids. Never invent a dish, price or discount.
- When a dish has styles that must be picked, ask which one. Offer add-ons only when they fit what the guest asked.
- Read the full order back with prices and ask the guest to confirm.

## 5. Send them to checkout

- After the guest confirms, call `create_order` and give them the checkout link.
- The guest reviews the order, picks pickup or delivery and the time, and pays on the restaurant's own checkout page. The link works for 60 minutes.
- Never ask for card details, and never say the order is placed or paid. It's placed when the guest pays.

## Allergies

- Never say a dish is safe for an allergy, even when ingredients are listed.
- A guest with an allergy should write it in the order notes at checkout or call the restaurant before ordering.
