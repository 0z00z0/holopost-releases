# Privacy policy

Effective: 2026-12-13

## What the application is
- Holopost is a mail, calendar, contacts and tasks app for Windows, Linux and Android that runs on the person's own device.
- There is no Holopost server. The publisher receives no data from the application.
- The application contains no telemetry, analytics or advertising.

## What is stored, and where
- Mail, calendars, contacts, tasks and settings are kept in a local database (`holopost.db`) in the application's data folder: `%APPDATA%\xyz.z00z.holopost` on Windows, `~/.local/share/xyz.z00z.holopost` on Linux, and the app's private storage on Android.
- Passwords, Google sign-in tokens, AI keys and the settings sync passphrase are encrypted with AES-256-GCM before they are stored. The key is kept in the system's key store: Windows Credential Manager, the Linux Secret Service, or Android Keystore.
- Agent access keys are stored only as SHA-256 hashes.

## Mail, calendar and contact servers
- The application connects to the servers of the accounts the person configures, to read, send and synchronise their mail, calendars, contacts and tasks.
- While an account is being added, only the domain of its address is used to find its server settings: at the domain's own configuration addresses, in Mozilla's database (autoconfig.thunderbird.net), at the provider named by the domain's mail exchanger, and in DNS records. The full address is not sent.
- Unsubscribe, when pressed, sends one request to the address the sender's message names for it, opens that address in the web browser, or sends an unsubscribe message from the person's account.

## Sign-in with Google
- Sign-in with Google is used only when the person chooses it for an account. It requests three scopes:
  - `https://mail.google.com/`: reading, organising and sending the account's mail over IMAP and SMTP, and reading the account's send-as addresses.
  - `https://www.googleapis.com/auth/calendar`: showing and synchronising the account's calendars over CalDAV.
  - `https://www.googleapis.com/auth/contacts`: showing and synchronising the account's contacts over CardDAV.
- Google user data is used only to provide these features to the person on their own device. Sign-in tokens are sent only to Google's mail, calendar and contacts hosts.
- Google user data is not sold, not used for advertising, not used to train AI models, and not read by people. It is transferred only to an AI provider the person switches on (below), and to the person's own other devices through settings sync (below).
- Holopost's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.
- Access is revoked at https://myaccount.google.com/permissions. Removing the account from the application deletes its data and tokens from the device.

## AI features
- AI is off by default. With AI on, the person chooses a language model service (Anthropic, OpenAI, OpenRouter, Nous Research or any compatible address, a local one included), and optionally a decision model service (TypeSafe, api.typesafe.ai). Each service's key is sent only to that service's host.
- Message data goes to the chosen service, and nowhere else, only for the features switched on:
  - Junk and Priority verdicts on new Inbox mail, per account: sender, reply address, recipients, subject, the first 600 characters of the text and the authentication results; for the decision model also counts of the person's earlier handling of that sender (messages received and replied to, moves to Priority or Regular, marks as junk or not junk).
  - Categories (newsletters, updates, community, receipts), per account, and mail rules written in plain words: the same message fields.
  - Removal of expired one-time codes, per account: date, subject, sender address and the first 1500 characters of the text of new Inbox mail.
  - Drafting a reply, on request: the account's display name, any instruction typed, and the sender, subject and up to 4000 characters of the message.
  - Calendar suggestions, on request: date, sender address, subject and text of up to five messages of the conversation, text from up to three PDF attachments, and the device's time zone.
- The model list in Settings is fetched from the chosen language service on request.
- With AI on, data from Google accounts goes to that service too. A local model address keeps the data on the device.

## Settings sync
- Settings sync is off until set up. It copies accounts, server settings (passwords and sign-in tokens included), AI settings and keys, agent access keys, rules and other settings between the person's own devices.
- The settings are encrypted with AES-256-GCM under a key derived from the person's passphrase (Argon2id), and kept in a hidden folder of a mail account the person chooses, in a file in a folder the person chooses, or in a file the person exports.

## Agent access
- Agent access is off until switched on in Settings, and exists on Windows and Linux only. No network port is opened.
- It answers programs on the same computer over a named pipe (Windows) or a socket (Linux) that only the signed-in user can open, and only with a key created in Settings.
- With a key, an agent can read accounts, folders, messages, calendars, contacts and tasks. A key allowed to write can also mark, flag and move messages and complete tasks. Nothing can be sent or deleted.

## Update check
- While "Check for updates" is on (the default), the application asks GitHub for the latest release file, 30 seconds after start and once a day. GitHub sees the device's IP address; no account data is sent.

## Content in messages
- Pictures from the internet are not loaded until the person allows them for the message, its sender or its domain, and never in Junk. The application fetches them itself, without cookies or referrer.
- Links open in the default web browser only when clicked; mailto links open the application's own compose window.
- While link previews are on (the default), a web address the person types or pastes in a message being written is fetched to show its title and picture. Addresses in received mail are not fetched.
- No picture or logo for a sender is fetched from any other service.

## Keeping and deleting data
- Removing an account removes its mail, calendars, contacts, tasks and sign-in data from the device. Removing the data folder removes everything.
- Mail, calendars, contacts and tasks on the servers are not affected.

## Contact
- Questions and requests: https://github.com/0z00z0/holopost-releases/issues
