---
description: "Connect Shopify to manage products, customers, and orders from your store"
---

# Shopify

Manage selected Shopify store data directly: browse and update products, look up customers, and review or update orders.


## What You Can Do

- **Products**: List, view, create, update, and delete products and variants
- **Customers**: Look up and update customer records
- **Orders**: Browse orders and update order details


## Setup

1. Open **Settings → Connectors**
2. Find **Shopify** and click **Set up**
3. Click **Open Shopify** to go to your Shopify admin
4. Go to **Settings → Apps and sales channels → Develop apps**
5. Click **Create an app** and name it (e.g., "Rebel AI")
6. Click **Configure Admin API scopes** and enable the scopes you need (e.g., `read_products`, `write_products`, `read_orders`, `write_orders`, `read_customers`, `write_customers`, `read_inventory`, `write_inventory`)
7. Click **Install app** and copy the **Admin API access token** (shown only once!)
8. Paste your store domain and access token back in Rebel

> **Requires**: A Shopify store with custom app development enabled.


## Tips

- **Browse products**: "Show me the 10 most recent products in my store" — Rebel lists them with prices and inventory
- **Check orders**: "What are my unfulfilled orders from this week?" — quick order status overview
- **Customer lookup**: "Find the customer record for sarah@example.com" — pull up full customer details
- **Products**: "Show me the newest products in my store"
- **Orders**: "Show unfulfilled orders from this week" or "Update that order"


## See Also

- [MCP-tools-and-other-knowledge-sources](library://rebel-system/help-for-humans/mcp-connectors-tools-and-integrations.md) -- overview of all connectors
