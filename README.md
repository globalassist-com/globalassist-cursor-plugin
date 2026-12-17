# GlobalAssist for Cursor

Global Assist LLC arranges local travel services with trusted local partners in eight countries: Madagascar (MadaAssist), Tanzania (TanzaniaAssist), Kenya (KenyaAssist), the Philippines (PhilippinesAssist), Indonesia (IndonesiaAssist), Vietnam (VietnamAssist), Cambodia (CambodiaAssist) and Mauritius (MauritiusAssist).

This plugin connects the agent to the public GlobalAssist MCP server (`https://mcp.globalassist.com/mcp`, Streamable HTTP, no sign-in).

## Tools
- Read: list_countries, search_offers, get_offer, find_transfer, get_faq, get_availability_policy, get_inquiry_status
- Write (send a real WhatsApp message to the number the traveler gives, only after explicit consent): submit_inquiry, book_instant_offer

Search and offer details cover Madagascar, Tanzania, Kenya, the Philippines, Indonesia and Vietnam. Cambodia and Mauritius are available by inquiry. Fixed-price airport transfers in Madagascar, Tanzania and Kenya can be booked directly; the traveler pays on a Stripe-hosted page, never inside the agent. Availability is not published online and is confirmed by the local team.

## Install
Install from the Cursor Marketplace, or add this to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "globalassist": { "url": "https://mcp.globalassist.com/mcp" } } }
```

No API key or configuration is needed.

## Links
- Website: https://globalassist.com
- Support: https://mcp.globalassist.com/support
- Privacy: https://mcp.globalassist.com/privacy
- Terms: https://mcp.globalassist.com/terms
