# Bean & Bolt order intake POC

## Customer

Bean & Bolt Roasters is a specialty coffee roaster. It sells roasted beans wholesale to about 40 cafés, bakeries and offices, and delivers Sunday to Thursday.

## What this app does

Wholesale customers send orders as free-text WhatsApp messages and emails, in whatever words they like. Dana reads each message and types the order into the orders spreadsheet that the roasting team works from.

**Not in scope:** payments, invoices, stock levels, and sending anything to customers. Dana stays in charge of what goes to the roasting team.

## Data

- Catalog: catalog.json
- Sample messages: sample-orders.json
- Order format:

```json
{
  "customer": "Harbor Books Café",
  "delivery_date": "2026-12-09",
  "items": [
    { "sku": "GUA-ANT-1K", "quantity": 2 },
    { "sku": "BRA-CER-1K", "quantity": 2 }
  ],
  "needs_clarification": false,
  "questions": [],
  "notes": ""
}
```

## Rules (always apply, no judgment needed)

- An order can contain only items from the catalog, by SKU.
- Quantities are whole bags.
- The minimum order is 3 bags.
- Deliveries are Sunday to Thursday. There are no deliveries on Friday or Saturday.
- An order received before 14:00 can be delivered on the next delivery day. An order received at 14:00 or later can be delivered on the delivery day after that, at the earliest.

<!-- TODO: the Google Doc version has an image here; write its content as text. -->

## Judgment calls (when to decide, when to ask)

- "The usual" means the customer's standing order (below).
- When the message does not say which bag size, ask. Do not guess.
- When the message asks for an item that is not in the catalog, do not substitute. Ask.

<!-- TODO: add the customers' standing orders. -->

## Never

- No substituting
- No guessed bag sizes
- No Friday or Saturday delivery

## Example

Message:

```json
{ "id": "S1", "customer": "Café Lior", "channel": "whatsapp", "received_at": "2026-12-06T09:12",
  "message": "Hi Dana, for Tuesday please: 6 kg house espresso and 2 kg Colombia. Thanks!" }
```

Order:

```json
{
  "customer": "Café Lior",
  "delivery_date": "2026-12-08",
  "items": [
    { "sku": "HOUSE-ESP-1K", "quantity": 6 },
    { "sku": "COL-HUI-1K", "quantity": 2 }
  ],
  "needs_clarification": false,
  "questions": [],
  "notes": ""
}
```

## App

- index.html posts each order to the n8n production webhook: https://beanandbolt.app.n8n.cloud/webhook/order
