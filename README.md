<img src="assets/logo.png" alt="inboxmcp logo" width="96">

# inboxmcp

[![MCP Badge](https://lobehub.com/badge/mcp/inboxmcp)](https://lobehub.com/mcp/inboxmcp)

Connect your email to AI assistants: search and read mail, draft and schedule replies, and organize folders. Works with IMAP mailboxes and Microsoft 365 work accounts, across several mailboxes.

inboxmcp is a hosted MCP server by [SERGO GmbH](https://inboxmcp.io/en/). This repository holds the public listing information.

## Connect

1. Create an account at [app.inboxmcp.io](https://app.inboxmcp.io) and add a mailbox.
2. Add this server to your MCP client (Streamable HTTP):

   ```
   https://mcp.inboxmcp.io/mcp
   ```

3. Sign in when your client opens the browser. Authentication uses OAuth.

Example configuration:

```json
{
  "mcpServers": {
    "inboxmcp": {
      "type": "http",
      "url": "https://mcp.inboxmcp.io/mcp"
    }
  }
}
```

## Try it

- What needs my attention in my inbox?
- Collect last month's invoices from my email with amounts and due dates.
- Which emails I sent in the last two weeks are still waiting for a reply?

## Tools

### Mailboxes and search

| Tool | What it does |
| --- | --- |
| `list_mailboxes` | Lists all mailboxes the current user has configured. |
| `list_folders` | Lists the folders of a mailbox with their message counts. |
| `search_mails` | Searches one folder by sender, subject, body and date, newest first. Messages and their read status stay unchanged. |
| `read_mail` | Reads one message with its body, headers and attachment names. |
| `read_mail_chunk` | Reads a further part of a very long message. |
| `get_attachment` | Returns a short-lived download link for one attachment. |
| `list_capabilities` | Lists the write actions and limits of the current plan. |

### Drafts and sending

| Tool | What it does |
| --- | --- |
| `draft_mail` | Saves a new draft, reply or forward in the Drafts folder. |
| `edit_draft` | Changes the text, subject or recipients of an existing draft. Everything else stays, including the quoted original. |
| `send_mail` | Sends a mail, reply or forward from the mailbox, once sending is enabled for the account and the mailbox. |
| `schedule_mail` | Schedules a mail to be sent later, up to 90 days ahead. |
| `list_scheduled_mails` | Lists scheduled mails, the next one first. |
| `reschedule_mail` | Changes the send time of a scheduled mail. |
| `cancel_scheduled_mail` | Cancels a scheduled mail and deletes it with its attachments. |

### Attachments for new mails

| Tool | What it does |
| --- | --- |
| `request_upload_url` | Returns a one-time upload URL for a file of up to 25 MB. |
| `upload_attachment` | Attaches a file from a Claude conversation. |
| `add_attachment` | Attaches a file from a ChatGPT conversation. |

### Organizing

| Tool | What it does |
| --- | --- |
| `create_folder` | Creates a folder, including missing parent folders. |
| `move_mails` | Moves one or more messages to another folder. |
| `update_mail_flags` | Marks messages as read or unread and sets or clears the flag. |
| `categorize_mails` | Adds or removes categories on messages. |

## Prompts

| Prompt | What it does |
| --- | --- |
| `daily_inbox_triage` | Sorts unread mail: moves newsletters and action items into folders and summarizes what stays in the inbox. |
| `weekly_catchup` | Summarizes the last days of mail across all your mailboxes, for example after a holiday. |
| `draft_replies` | Goes through unread mail and saves reply drafts in the Drafts folder for you to review. |

## Plans

The Free plan includes one mailbox with read access and 500 calls per month. Paid plans add the write tools. See [pricing](https://inboxmcp.io/en/pricing/).

## Links

- [Website](https://inboxmcp.io/en/)
- [Privacy policy](https://inboxmcp.io/datenschutz.html)
- [Terms](https://inboxmcp.io/agb.html)
