# System Administration and Maintenance

This page contains more advanced guides for managing the core n8n system.

---

### How to Update a Workflow

When a new version of a workflow is released in the project's [GitHub Repository](https://github.com/your-username/your-repo-name), you will need to update it in your n8n instance.

1.  **Get the Workflow JSON:** Go to the repository and find the `.json` file for the workflow you need to update (e.g., `/n8n_workflows/Core_Logic_Engine_Workflow.json`). Open the file and copy its entire contents to your clipboard.
2.  **Open the n8n Workflow:** In your n8n dashboard, open the corresponding workflow that you want to update.
3.  **Delete the Old Nodes:** Click anywhere on the blank canvas area, press `Ctrl+A` (or `Cmd+A` on Mac) to select all nodes in the workflow, and then press the `Delete` key.
4.  **Paste the New Nodes:** Click on the blank canvas again and press `Ctrl+V` (or `Cmd+V`) to paste the new workflow structure you copied from GitHub.
5.  **Reconnect Credentials:** The new nodes will likely have question marks (`?`) on them. You will need to re-select your credentials. Click on each node with a question mark (e.g., Google Sheets, Telegram, Google AI) and select the correct credential from the dropdown menu.
6.  **Save the Workflow:** Click the "Save" button to save your changes.
7.  **Activate the Workflow:** Ensure the green toggle at the top right of the screen is switched **ON**.

---

### Managing Credentials

All sensitive API keys and tokens are stored securely in n8n's Credentials store. They are never saved to GitHub. If a key expires or needs to be changed (e.g., you create a new Telegram bot), you must update it here.

1.  **Navigate to Credentials:** In your n8n instance, click on "Credentials" from the left-hand menu.
2.  **Find the Credential:** A list of all your stored credentials will appear. Find the one you need to update (e.g., "Google Service Account," "Telegram Bot API").
3.  **Edit the Credential:** Click the pencil icon (or the three dots and then "Edit") for that credential.
4.  **Replace the Secret:**
    *   For an API key, simply paste the new key into the text field.
    *   For a Google Service Account, you will need to paste the entire contents of the new `.json` key file.
5.  **Save:** Click the "Save" button. The new credential will now be used by all workflows that reference it.

---

### Backup & Disaster Recovery

The project has two main components that need backing up: the configuration files and the database.

*   **Configuration Files (Google Sheets):** An n8n workflow named `Backup Automation` is designed to run on a nightly schedule. It automatically saves a timestamped `.csv` version of every configuration sheet to a "Backups" folder in Google Drive. If you accidentally delete or corrupt a sheet, you can restore it from this folder.
*   **State Database (Postgres):** The primary backup for the database containing user conversation states is managed by our hosting provider, **Render**. Render performs automated daily backups. To restore the database, you must follow Render's official documentation for their database services.

---

[⬅️ Back to Home](./Home)