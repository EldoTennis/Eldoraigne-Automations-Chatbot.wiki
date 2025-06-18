# Welcome to the Operator's Manual!

This Wiki is the primary documentation for the system's day-to-day administrator. It contains user guides, "how-to" articles for maintenance, and troubleshooting steps.

---

## System Overview

This system is an automated chatbot that interacts with users on Telegram. Its goal is to provide information and perform tasks, reducing the manual workload for the club committee.

The system is built on a "Platform-Agnostic" model. This means we have:
*   **A Telegram Adapter:** A lightweight n8n workflow that just talks to Telegram.
*   **A Core Logic Engine:** A powerful central n8n workflow that contains all the "brains" of the bot, like managing conversations, talking to the AI, and reading from Google Sheets.

This design makes the system very stable and easy to expand to other platforms like WhatsApp in the future.

---

## Site Index

Find the information you need on the following pages:

*   **[How-To Guides](./How-To-Guides):** Step-by-step instructions for common administrative tasks like adding users and changing menus.
*   **[Troubleshooting Guide](./Troubleshooting-Guide):** Solutions for common problems like "the bot isn't responding."
*   **[System Administration & Maintenance](./System-Administration-and-Maintenance):** More advanced guides on managing the n8n workflows and credentials.

---

### Security at a Glance: The Google Service Account

The system does **not** use a real person's Google account. It uses a special, secure **Google Service Account**.

- This is a "robot" user that only has permission to access the specific files and folders we share with it.
- All Google Sheets used by the bot must be placed in a central Google Drive folder (e.g., "n8n Automation Files").
- Access is granted by sharing that folder with the Service Account's unique email address.
- This ensures the bot can never access personal emails, calendars, or other private documents.
