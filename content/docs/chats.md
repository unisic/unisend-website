---
title: "Chats and messages"
description: "Writing, replying, reacting, polls, photos and voice messages, and keeping the chat list in order."
order: 5
group: "Using Unisend"
---

## Writing

- Markdown formatting as you type, such as `**bold**` and `` `code` ``, and `||spoiler||`, which stays covered until tapped.
- Mentions, and a draft kept for each chat.
- Messages you send wait in a queue that survives going offline and restarting the app; they go once the connection is back.
- On the desktop, **Enter sends** in Settings, Chats decides what Enter does. Turned off, Enter adds a line and Ctrl+Enter (Command+Enter on macOS) sends. On a phone, the keyboard's Enter always adds a line.

## Acting on a message

- Reply, react, edit, forward to up to 5 chats, and delete for everyone or only for you.
- Threads: a message with replies in a thread shows how many; a tap opens the thread in the chat's place. **Reply in thread** in the message menu starts or continues one. Replies in a thread stay out of the chat.
- Select text: on the desktop, drag over a message's text, across several messages in reading order, double click for a word, triple click for a line, then Ctrl+C or **Copy text** in the message menu. A click on the text selects nothing and does not react. On a phone, **Select text** in the message menu.
- E-mail addresses open the mail app, phone numbers the dialer (copied on a computer), Matrix IDs and room aliases open New chat, and sites written without https:// open in the browser. Codes and long numbers are underlined; a tap copies them.
- A link whose text names another site than the one it opens asks before opening. matrix.to and matrix: links open the chat or message they point to. **Copy link** is in the message menu.
- The reaction bar shows six reactions. Settings, Chats, Reactions chooses which six and in what order, and what a double tap on a message gives.
- Polls: create one, vote, end it.
- Contact cards, and disappearing messages where the network allows them.

## Photos, videos, files and voice

- Send photos, videos and files with a caption. On the desktop, drag them in or paste them.
- Before a photo or video goes, Unisend removes location and camera details from it (JPEG, PNG, WebP, GIF, HEIC, AVIF, MP4, MOV, WebM, MKV). Any other picture is drawn anew, which leaves the details behind.
- A video the network refuses, or one in a format that cannot be cleaned, can be made into an MP4 on the device first: with ffmpeg on the desktop, with the phone's own codecs on Android.
- A full-screen picture viewer with zoom, and a video player on Android and Linux (on macOS and Windows, videos open in the system's player). A double tap on either side skips 10 s; a button sets the speed to 1x, 1.5x or 2x.
- Photos and videos someone sends within a minute are one pile, the first on top with the count in its corner. Each opens on its own, and the viewer pages through them. A caption wider than its picture widens the picture.
- A received video without a thumbnail shows its first frame, and a video sent from Linux carries one.
- Voice messages are recorded and played inside the chat on Android and Linux, with a waveform even when the sender's app gave none. On macOS and Windows, audio opens in the system's player.
- On the desktop, files opened from a chat and saved media go to the Downloads folder.
- Each chat's info page holds its media, links and files.
- Send your location from Android.

Settings, Data and storage, **Media auto-download** decides what downloads by itself on mobile data, on Wi-Fi and when roaming. Media that does not shows its size; a tap downloads it.

## The chat list

- Chat folders: chips over the chat list. The built-in ones (All, Unread, Direct, Groups, Unanswered, Drafts, one per network, Low priority) fill themselves; your own are a name and the chats you pick. Settings, Chats, Chat folders manages them. They stay on this device.
- Each chat shows its network's mark on its picture.
- Archive, pin, mark as unread, and mute for 1 hour, 8 hours, 1 day, 7 days or always. Mentions still notify in a muted chat.
- Swipe a chat row left or right for an action; Settings, Chats chooses which.
- **Keep muted chats archived**: new messages do not bring a muted chat back from the archive.
- Message requests and invitations: accept, decline or block.
- Note to self, the same chat Beeper keeps.

## Search

Search across all chats runs on an index kept on the device; nothing is sent to a server to search. A chat's own search can filter by media, links, files, sender and time.

Settings, Data and storage, **Keep messages** (30 days, 1 year or forever) decides how long older messages stay in that index. The server keeps everything.

## Groups

Add and remove members, and change the name and picture, where your role in the group allows it.

## Look

Settings, Appearance: dark, light or system theme, English or Polish, a chat color, a wallpaper (shown with the dark theme), text size, and large type for messages made only of emoji. A chat can have its own color and wallpaper, set from its info page.

Settings, Chats, **Reduce motion** uses fewer animations, whatever the system setting says.
