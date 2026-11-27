
# Sip Sip ☕

### Order coffee like you text.

Sip Sip is an automated café ordering system that lets customers place orders through Messenger using natural language in Arabic, English, or Franco.

Instead of navigating a complicated ordering menu, customers can simply type something like `3ayez 2 latte`. The system understands the order, builds the cart, calculates the total, and notifies the kitchen.

**Built with n8n, Google Sheets, Gemini, Messenger, and Telegram.**

[Live Demo](https://justafish-y.github.io/sip-sip/) · [View the Menu](https://justafish-y.github.io/sip-sip/#menu)

---

## ✨ Features

- **Multilingual ordering:** Understands Arabic, English, and Franco.
- **Natural language processing:** Customers can order using everyday messages instead of a fixed command format.
- **Automated cart management:** Builds customer carts and calculates order totals.
- **Live menu management:** Reads menu items, prices, availability, and keywords from Google Sheets.
- **Sold-out item handling:** Prevents customers from ordering unavailable items.
- **Business hours and order limits:** Applies ordering rules before accepting requests.
- **Kitchen notifications:** Sends order alerts to the kitchen through Telegram.
- **Automated replies:** Keeps customers informed about their orders.

## 🛠️ Tech Stack

| Technology | Purpose |
| --- | --- |
| n8n | Workflow automation and order processing |
| Google Sheets | Menu, pricing, carts, and order data |
| Gemini | Interpreting customer messages |
| Messenger | Customer ordering interface |
| Telegram | Kitchen notifications |
| HTML, CSS, JavaScript | Website and interactive demo |

## ⚙️ How It Works

Sip Sip follows a simple four-step ordering process:

1. **Customer sends a message:** The customer places an order through Messenger in Arabic, English, or Franco.
2. **AI interprets the request:** Gemini identifies what the customer wants without determining prices.
3. **Workflow processes the order:** n8n uses the menu data and business rules to validate items, calculate totals, and manage the cart.
4. **Kitchen receives the order:** Telegram sends a notification to the kitchen, and the customer receives an automated reply.

The menu sheet is the source of truth for item availability and pricing. This keeps the ordering logic separate from the AI interpretation.

## 🖥️ Website Demo

The website includes an interactive café menu, a simulated customer chat, an execution log, and a kitchen dashboard.

The demo allows visitors to:

- Browse and search the café menu.
- Try placing orders using natural language.
- See how the cart and order totals change.
- View simulated workflow execution steps.
- Explore how the kitchen receives orders.

**Note:** The website's chat runs locally in the browser. It does not send real messages or create live orders. It uses a simple word matcher instead of Gemini, while simulating the workflow's ordering logic.

## 📦 Project Downloads

The website includes downloadable resources for running and exploring the automation:

| File | Description |
| --- | --- |
| `workflow.json` | The n8n workflow for the ordering automation |
| `menu.csv` | Menu items, prices, availability, and keywords |
| `orders.csv` | Order data structure |
| `carts.csv` | Customer cart data structure |

You can access these files through the [Downloads section](https://justafish-y.github.io/sip-sip/#downloads) of the website.

## 🚀 Getting Started

To explore the project:

1. Visit the [live website](https://justafish-y.github.io/sip-sip/).
2. Browse the menu and try the interactive chat.
3. Download the workflow JSON and CSV files from the Downloads section.

To run the automation using your own accounts:

1. Import the workflow JSON into n8n.
2. Set up the required Messenger, Google Sheets, Gemini, and Telegram credentials.
3. Connect the workflow to your menu, orders, and carts spreadsheets.
4. Configure the menu, business hours, and order limits.
5. Test the workflow before connecting it to a live ordering channel.

The workflow requires appropriate credentials and configuration before it can process real customer orders.

## 🎯 Project Goal

Sip Sip demonstrates how AI and workflow automation can simplify everyday business operations.

The project combines natural language understanding with deterministic business logic to create a practical ordering system that reduces manual work, improves the customer experience, and keeps the kitchen informed.

## 👨‍💻 Author

**Ahmed Emad**

A portfolio project exploring AI automation, workflow design, and practical applications of n8n.

[GitHub](https://github.com/justafish-y) · [Live Project](https://justafish-y.github.io/sip-sip/)
