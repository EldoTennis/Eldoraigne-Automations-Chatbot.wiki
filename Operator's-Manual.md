# Welcome to the Operator's Manual!

This Wiki is the primary documentation for the system's day-to-day administrator. It contains user guides, "how-to" articles for maintenance, and troubleshooting steps.

---

## 1. System Overview & Security

This system is an automated chatbot that interacts with users on Telegram. Its goal is to provide information and perform tasks, reducing the manual workload for the club committee.

### 1.1. How it Works (Architecture)
The system is built on a "Platform-Agnostic" model. This means we have:
*   **A Telegram Adapter:** A lightweight workflow that just talks to Telegram.
*   **A Core Logic Engine:** A powerful central workflow that contains all the "brains" of the bot, like managing conversations, talking to the AI, and reading from Google Sheets.

This design makes the system very stable and easy to expand to other platforms like WhatsApp in the future.

### 1.2. How it Connects to Google (Security)
The system does **not** use a real person's Google account. It uses a special, secure **Google Service Account**.
*   This is a "robot" user that only has permission to access the specific files and folders we share with it.
*   All Google Sheets used by the bot must be placed in a central Google Drive folder (e.g., "n8n Automation Files").
*   Access is granted by sharing that folder with the Service Account's unique email address.
*   This ensures the bot can never access personal emails, calendars, or other private documents.

---

## 2. Day-to-Day Administration

All of the bot's configurations are managed in a central Google Sheet for easy access.

#### 2.1. How to Add or Change User Roles
To give a user new permissions (e.g., make them a committee member), you need their unique Telegram `chat_id`.
1.  Ask the new user to send any message to the bot.
2.  In the n8n workflow execution logs for the "Telegram Adapter," find their `chat_id`.
3.  Open the `Member_List` Google Sheet.
4.  Add a new row with their `chat_id`, their `user_name`, and their assigned `role` (`committee`, `member`, or `unknown`). The bot will recognize their new role on their very next message.

#### 2.2. How to Change Menu Options
1.  Open the `Menu_Structure` Google Sheet.
2.  Find the row for the menu you want to change (e.g., `main_menu_committee`).
3.  To change the text for a numbered option, simply edit the text in the `option_x_text` column. The bot will automatically number the options it displays based on the column order.
4.  The changes will be live immediately.

#### 2.3. How to Update Message Templates
1.  Open the `Message_Templates` Google Sheet.
2.  Find the rows for the template you want to change (e.g., `comms_wednesday_whatsapp`).
3.  You can change the text of `fixed` lines or change the prompts for `ai_generated` lines directly in the sheet's `content` column.
4.  **Important:** Do not change the `line_number` or `template_name` unless you are coordinating with a developer, as this can affect the n8n workflow.

#### 2.4. How to Update the Duty Roster
1.  Open the `ETC Duty Roster 2025` Google Sheet.
2.  Add or edit the rows as needed.
3.  Ensure the date format in the `Date` column is `DD-Mon-YYYY` (e.g., `18-Jun-2025`).

---

## 3. Troubleshooting Guide

#### 3.1. "The bot isn't responding."
- **Is the n8n workflow active?** Go to your n8n dashboard and ensure the "Telegram Adapter" workflow has the green toggle switched on.
- **Check the execution logs.** Look at the "Executions" panel in n8n to see if the workflow is running or hitting an error. The error message will often point to the problem (e.g., a credential error).

#### 3.2. "A user isn't getting the right menu."
- This is almost always a `chat_id` issue. Double-check that their `chat_id` in the `Member_List` sheet is correct and that their `role` is spelled correctly in lowercase.

#### 3.3. "The duty roster lookup failed."
- This is a date format issue. Ensure the date in the `ETC Duty Roster 2025` sheet matches the format the bot is looking for (`DD-Mon-YYYY`).

---

## 4. n8n Workflow Management

#### 4.1. How to Update a Workflow
When a new version of a workflow is released in the project's [GitHub Repository](link-to-your-repo-here), follow these steps:
1.  Go to the repository and find the `.json` file for the workflow you need to update (e.g., `Core_Logic_Engine_Workflow.json`).
2.  Copy the entire contents of the file.
3.  In n8n, open the corresponding workflow.
4.  Click anywhere on the blank canvas, press `Ctrl+A` (or `Cmd+A`) to select all nodes, and press `Delete`.
5.  Click on the blank canvas again and press `Ctrl+V` (or `Cmd+V`) to paste the new workflow structure.
6.  Save the workflow.

#### 4.2. Managing Credentials
All sensitive API keys and tokens are stored securely in n8n's Credentials store. To update a key:
1.  In n8n, go to the "Credentials" section from the left-hand menu.
2.  Find the credential you need to update (e.g., "Google Service Account," "Telegram Bot API").
3.  Click to edit it, replace the old key/file with the new one, and save.