# Privacy Policy for Race Announcer Bot

**Last Updated:** October 17, 2026  
**Repository:** [https://github.com/BitPatty/race-announcer-bot](https://github.com/BitPatty/race-announcer-bot)

This Privacy Policy explains how **Race Announcer Bot** ("the Bot", "we", "us") collects, uses, handles, and protects user data when added to a Discord server or interacted with by users.

---

## 1. Information We Collect

### A. Automatically Collected Data
To operate effectively within Discord servers, the Bot collects minimal technical metadata provided by the Discord API:
- **Guild (Server) IDs & Channel IDs:** Stored to associate server-specific configuration settings and route race announcements to designated channels.
- **User IDs & Role IDs:** Processed in-memory to verify admin/moderator permissions before executing configuration commands.

### B. Message Content
When the privileged **Message Content Intent** is active, the Bot processes the text content of messages sent in channels it has access to. 
- Message text is analyzed **strictly in-memory** to identify bot command prefixes and arguments.
- **No user message content is saved, logged, or stored** in any database or file system. Non-command chat messages are immediately discarded.

---

## 2. How We Use Information

We use the collected metadata strictly to:
- Route live race announcements, updates, and telemetry to designated Discord channels.
- Execute user-requested prefix commands and configuration changes.
- Maintain server-specific bot preferences.

We **do not**:
- Sell, rent, or trade any user or server data to third parties.
- Build user profiles, track user behavior across servers, or use data for advertising/marketing.

---

## 3. Data Retention and Storage

- **Configuration Data:** Guild IDs and designated channel settings are retained only for as long as the Bot remains in the server or until configuration is reset by an administrator.
- **Transient Data:** Command inputs and message contents exist only in memory during command execution and are instantly purged.
- **Logs:** System error logs may capture transient operational metadata (such as command execution failures) but never log raw message content or personal data.

---

## 4. Data Sharing and Third-Party Services

The Bot does not share personal user data with third parties. Telemetry or live race data retrieved from external APIs (such as race platforms or timing APIs) is processed solely to format and display public race status updates in your Discord server.

---

## 5. User Rights and Data Removal

Server administrators and users have full control over their data:
- **Server Removal:** Removing (kicking or banning) the Bot from a Discord server immediately halts all data processing for that server.
- **Data Deletion Requests:** Server administrators can request the complete purge of stored server configuration settings by opening an issue on the [GitHub Repository](https://github.com/BitPatty/race-announcer-bot/issues).

---

## 6. Changes to This Policy

We may update this Privacy Policy from time to time to reflect updates to the Bot's features or Discord Developer Requirements. Updated policies will be published directly to the project repository.

---

## 7. Contact Information

For questions, concerns, or data requests regarding Race Announcer Bot, please open an issue or pull request on the official repository:
- **GitHub Repository:** [https://github.com/BitPatty/race-announcer-bot](https://github.com/BitPatty/race-announcer-bot)
