# Speaker notes

Send notes from your phone to a laptop screen in real time, for someone giving a talk.

1. Open the site on the laptop. It shows a QR code.
2. Scan the code with your phone and type a note. It appears on the laptop in large text.

Bookmark the laptop's address (including the part after `#`) to keep the same room.

## How it works

One static page, hosted on GitHub Pages. Notes travel through [ntfy.sh](https://ntfy.sh), a public relay, on a topic named by the random code after `#` in the address. Anyone who has the link can read and send notes, and ntfy.sh keeps them for about 12 hours, so don't send anything private.
