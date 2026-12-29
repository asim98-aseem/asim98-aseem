<img src="sunrise.jpg" alt="Sunrise over flat fields near Darya Khan, Punjab, with a line of trees against the light">

# M Ibrahim Asim

**I build records that people can trust with their money.** I started with the farm. Now I'm building for construction sites too.

I'm the founder of Ghazali, and I work from Pakistan. The idea behind Ghazali is an old one: a khata, the farm's account book. What I care about is that nobody can quietly change it, lose it, or be shut out of reading it.

## What I'm building

### 🌾 [Ghazali](https://www.rizqagros.com/ghazali), the farm's ledger

One record of everything a farm does: every rupee, every field, every hand. Its first farm is RizqAgros, 43 acres in the Thal at Darya Khan.

- **Sealed:** a page can't be edited once it's written. A correction goes on a new page.
- **Works offline:** an entry made in a field with no signal is kept on the phone and sent later.
- **Saved once:** if a weak signal sends the same entry twice, the book keeps one.
- **Plain words:** the accounts underneath are double-entry, and the farmer never has to see a debit or a credit.

### 🏗️ [Claimyard](https://claimyard-calc.vercel.app), for contractors

A free calculator for one hard question: when the price of cement, steel and diesel moves, how much more, or less, is this month's bill worth? It follows the Pakistan Engineering Council formula and shows every step of the working.

### 🔁 [odoo-shopify-connector](https://github.com/RizqAgros/odoo-shopify-connector), open source

Sends products from an Odoo business system to a Shopify store and brings the orders back. I built it around three ways these links fail in real use, and each guard has a test that breaks if you take it out.

`37 unit tests` · `19 integration tests` · `MIT`

## The small things

Most people never notice these, and that's how it should be.

- Claimyard writes **Rs 12,50,00,000**, the way people here read money, and not 125,000,000.
- When you share a Claimyard result, your figures travel inside the link itself, in the part a browser never sends to a website. We see them only if you choose to attach them to feedback.
- Shopify can answer "200 OK" to a change it has refused. The connector [reads the refusal](https://github.com/RizqAgros/odoo-shopify-connector/blob/main/tests/test_shopify_client.py) and says so.
- When Shopify says slow down, the connector works out the wait, 9.5 seconds in its test, and doesn't guess.
- One test exists only to stop someone ["simplifying" a safe comparison](https://github.com/RizqAgros/odoo-shopify-connector/blob/main/tests/test_shopify_signature.py) into an unsafe one.

## How I work

I decide what gets built and how it should feel. AI agents write much of the code, to rules I set. A change is finished when something that didn't write it has checked it: a test, a fresh reviewer, or the live app itself.

## Say hello

**ibrahimasimec@gmail.com**

I'm open to remote and contract work where the records have to be right.
