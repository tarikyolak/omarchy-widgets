# OmaChat 1.4.2

OmaChat is a terminal-style chat widget for OmaLauncher. It needs OWL 29 or later.
The 3×2 home tile shows the current room, connection status and three recent messages.
Tap **open chat**, then **CONNECT** to join. The default room is `#general`.

## Upgrading from 1.0

This release switches the default chat from `chat.omachat.workers.dev` to Rock's production service at
`owlchat.omch.workers.dev`. The two services have separate room histories and identities.
Old messages and moderation tokens stay with the original service. The new service
issues its own identity token. A saved nickname is a preference and may already be in use.
The widget stores its author and moderation tokens in encrypted OWL secret states.

## Temporary access to the original chat

Tap **#temporary** in the room bar, then **CONNECT**. This opens the original
server's public `#general` channel. Everyone in that channel can read what you send.
The temporary view supports text messages and uses its own nickname, moderation
token, draft and chat history. It shows up to 100 events from the last 24 hours.
Select a Rock room to return to the new service. Use the room bar for
`#temporary` because `/join` goes to Rock's server.

## Using chat on Rock's server

- Choose a room from the room bar or use `/join room`. Use `/nick name` to change your nickname.
- Tap a message for actions such as replying, copying, blocking or reporting.
- Use the globe to choose a language and turn on auto-translation. A checkmark indicates
  that it is on. The palette opens the theme picker.
- Use `/help` for commands. `/clear` hides messages locally.
- Tap **About** for the version and credits.

## Privacy

Public rooms share messages with other participants. The service stores history until
the author or an administrator removes it. Private messages are visible to the service
and the intended participants. They lack end-to-end encryption.

Auto-translation sends text to Google Translate or Cloudflare Workers AI. Translation
of private messages has a separate opt-in. Links and images can lead to external sites.
The camera and file buttons open the service's browser upload page.

## Credits

Original creator: tarikyolak (Tarık Yolak)  
Additional features: Rock (fserg37)

Based on [OwlChat 1.4.2](https://github.com/fserg37/owlchat/tree/81fb6ec826ad4cee25874c5d334c8a5e749a0efb).
The widget is MIT licensed. See the copyright and license in `widget.owl`.
