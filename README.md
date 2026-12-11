# D2C E-Commerce AI Automation Suite (n8n)

Production-ready workflow automations built in **n8n** for Shopify D2C brands, integrating **PostgreSQL**, **WhatsApp Business API / Twilio**, and **LLMs** for customer lifecycle management and store operations.

## Workflows Included

### 1. AI-Powered Abandoned Cart Recovery (`abandoned-cart-recovery.json`)
- **Trigger:** Real-time Shopify checkout webhook.
- **Logic:** Logs checkout sessions in PostgreSQL, routes 90% to active recovery and holds a 10% control group, verifies order status via Shopify API before sending, and dispatches a personalized 2-stage WhatsApp sequence.
- **Stack:** `n8n` • `Shopify API` • `PostgreSQL` • `Twilio / WhatsApp` • `LLM`

### 2. Lead Capture & 24-Hour Discount Follow-Up (`lead-capture-followup.json`)
- Captures new storefront leads and triggers automated timed follow-up offers.

### 3. Post-Order Fulfillment Tracking (`post-order-tracking.json`)
- Sends automated order confirmation and shipping milestone updates.

### 4. Low-Stock Inventory Alerts (`inventory-alerts.json`)
- Monitors SKU stock levels and alerts operations teams before stockouts occur.

### 5. AI Customer Support Chatbot (`ai-support-chatbot.json`)
- Handles common order, sizing, and policy inquiries automatically.

## Setup & Usage
1. Download any `.json` file from this repository.
2. In your n8n instance, open a blank workflow and select **Import from File** (or paste the JSON directly onto the canvas).
3. Reconnect your Shopify, PostgreSQL, WhatsApp/Twilio, and LLM credentials in the highlighted nodes.
