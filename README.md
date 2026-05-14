# Warranty Tracker

A simple, single-file web application to track product warranties. Just paste your receipt text, and let Claude extract the details and track the expiry for you.

## Features

- **Automatic Extraction**: Paste raw receipt text, and Claude (AI) pulls out the item name, store, purchase date, and price.
- **Smart Estimation**: Claude estimates the warranty period based on the product type if it's not explicitly stated.
- **Expiry Tracking**: View all your tracked items in a clean list, sorted by warranty expiry.
- **Color-Coded Status**:
  - 🟢 **Safe**: Warranty is valid for more than 30 days.
  - 🟡 **Expiring Soon**: Warranty expires within the next 30 days.
  - 🔴 **Expired**: Warranty has already passed.
- **Privacy Focused**: No backend, no server, and no database. Everything is saved in your browser's `LocalStorage`. Your API key is also stored locally.

## Tech Stack

- **HTML5 & CSS3**: Pure, modern UI in a single file.
- **Vanilla JavaScript**: Handles all logic and state management.
- **Claude API (Anthropic)**: Powering the data extraction and estimation.
- **LocalStorage**: Used for persistence across browser sessions.

## Getting Started

1.  **Open the App**: Simply open `index.html` in any modern web browser.
2.  **Set Your API Key**:
    - Click the ⚙️ **Settings** button in the top right.
    - Enter your Anthropic API Key (it must have access to Claude 3 models).
    - Click **Save Settings**.
3.  **Add a Receipt**:
    - Paste receipt text into the "Add Receipt" box.
    - Click **Extract Data with Claude**.
4.  **Confirm and Save**:
    - Review the extracted information.
    - Adjust the warranty period if necessary.
    - Click **Save to Tracker**.
5.  **Track Your Items**:
    - Your items will appear in the tracker list, color-coded by their warranty status.

## Security Note

This application uses the `anthropic-dangerous-direct-browser-access` header to call the Anthropic API directly from your browser. This is intended for personal, local tools. **Never share your version of this file with your API key hardcoded.**
