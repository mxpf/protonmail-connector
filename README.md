<img src="assets/proton-mail-connector-logo.png" alt="Proton Mail Connector logo" width="160" height="160">

# Proton Mail Connector

Use an AI assistant to find and read email in Proton Mail, prepare replies and help organize your inbox.

The connection runs on a server you control. It uses Proton Mail Bridge, Proton's own software for connecting other mail applications to your account.

This is an independent project, not an official Proton product.

## What it can help with

- Find a message or conversation without opening one folder at a time.
- Read messages and attachments, including messages whose text is stored inside an HTML layout.
- Prepare drafts, replies and forwarded messages.
- Move messages between folders and change their read or starred status.
- Read connected calendar feeds. It cannot edit calendars or send invitations.

Sending has a preview and confirmation step. The assistant is instructed to send only with your explicit permission, and the connector prevents the same send permission from being reused. If delivery is uncertain, it does not automatically send another copy.

## Where the information goes

![The assistant connects to the hosted connector, which uses Proton Mail Bridge to reach the owner's mailbox.](assets/how-it-works.png)

The server can read mail through Bridge. When an assistant reads a message, that message is also shared with the assistant's service. Proton's encryption does not extend through that separate AI service.

The public connection requires sign-in and is restricted to the configured owner. Publishing this source code does not give anyone access to that mailbox.

## Using it yourself

This repository documents an owner-specific installation. It is not a public email service or a one-click installer for any Proton account. Running another instance takes server administration and some development work.

The [deployment guide](deploy/README.md) explains the hosting arrangement and what needs to be configured. The [technical reference](TECHNICAL.md) covers development, message recovery and the safeguards around changes. The [maintenance guide](docs/maintenance.md) describes forwarding, attachments, conversation lookup and the remaining limits.
