# Mazag Café (مزاج) — Order coffee by DM

A bot that takes café orders from Messenger and Instagram in Arabic, English or Franco. Gemini reads what the customer means. Every price and total comes from a Google Sheet. Built with n8n.

## Workflows
| File | What it does |
|---|---|
| `Mazag_1_DM_Orders.json` | Reads each DM, updates the cart, confirms orders, replies, and alerts the kitchen on Telegram |
| `Mazag_2_Kitchen_Special_Errors.json` | Kitchen status form, 9:00 daily Facebook post, and error alerts |

## Order rules
- Delivery is 25 EGP; pickup is free.
- Orders are confirmed from 8:00 to midnight, Cairo time.
- At most 20 of one item. Unavailable items are never added.
- Delivery needs an address.
- Unreadable messages and complaints go to a person.

## Setup
1. Create a Google Sheet with the tabs `Menu`, `Carts`, `Orders`, `Specials`, `Errors`.
2. Create n8n credentials for Google Sheets, Gemini, Telegram, the Facebook Page and the Meta app.
3. Import both files and pick the credentials on each node.
4. Replace `PASTE_SPREADSHEET_ID`, `PASTE_TELEGRAM_CHAT_ID`, `PASTE_PAGE_ID`, `PASTE_META_APP_ID` and `YOUR-N8N-DOMAIN`.
5. In workflow 1, set workflow 2 as the Error workflow.
6. Protect the kitchen form (`/form/mazag-kitchen`) with authentication, so only staff can change orders.
7. Test with the `Test Message` node, then activate workflow 2 and then workflow 1.

## Dashboard
Open `dashboard.html` and load the Excel export of the sheet. The file stays in your browser. Do not commit it, because it holds customer IDs and addresses.

## Credit
Based on the OMNA n8n Automation Track student build guide.
