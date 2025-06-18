# Troubleshooting Guide

This page provides solutions for common problems that may arise.

---

### "The bot isn't responding at all."

This usually indicates a problem with the n8n instance or the core Telegram connection.

1.  **Is the n8n workflow active?** Go to your n8n dashboard. On the "Workflows" screen, ensure the "Telegram Adapter" workflow has the green toggle switched **ON**. If it's off, the bot is deactivated.
2.  **Check the n8n execution logs.** Go to the "Executions" panel in n8n. If a user sends a message and no new execution appears, it means n8n is not receiving the message from Telegram. This could be a problem with the trigger configuration or Render hosting. If an execution appears but has a red status, it means the workflow ran but hit an error.
3.  **Inspect the Error:** Click on the failed execution. The node highlighted in red is where the error occurred. Click on it and go to the "Error" tab to see the details. This will often point to the exact problem (e.g., a credential has expired, a Google Sheet was renamed).

---

### "A user isn't getting the right menu."

This is almost always a permissions or configuration issue in the `Member_List` Google Sheet.

1.  **Verify the `chat_id`:** Get the user's `chat_id` from the n8n execution logs. Ensure it matches the entry in the `Member_List` sheet **exactly**. There should be no extra spaces or characters.
2.  **Verify the `role`:** Check the `role` column for that user. The only valid roles are `committee`, `member`, and `unknown` (all lowercase). Any other value will likely result in the user being treated as "unknown."
3.  **Check Sheet Permissions:** Ensure the `Member_List` sheet is shared with the Google Service Account and that the Service Account has at least "Viewer" permissions.

---

### "The automated Duty Roster lookup failed."

The bot will report that it couldn't find anyone and present the manual list. This is almost always a data format issue.

1.  **Check the Date Format:** Open the `ETC Duty Roster 2025` Google Sheet. Find the row for the date in question. The value in the `Date` column **must** be in the exact format `DD-Mon-YYYY` (e.g., `25-Jun-2025`). Any other format like `25/06/2025` or `June 25, 2025` will cause the lookup to fail.
2.  **Check for Extra Spaces:** Ensure there are no accidental spaces before or after the date in the cell.

---

### "The bot used an old tagline or creative idea."

The bot's "memory" of past communications is the `Log_Wednesday_Social` Google Sheet. If it's repeating ideas, it means the log might be out of sync.

1.  **Check the Log Sheet:** Ensure that after every successful communication run, a new row was correctly added to the log sheet.
2.  **Provide Feedback to the AI Prompt:** If the AI is generating repetitive content even with a full log, the prompt might need adjustment. Open the `Message_Templates` Google Sheet and find the `ai_generated` line for the tagline or creative sentence. You can make the prompt more specific, for example: *"Generate a catchy tagline. Do not use themes related to [old theme 1] or [old theme 2]."*

---

[⬅️ Back to Home](./Home)