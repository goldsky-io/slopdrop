# Changelog

## 2026-12-27

**Muted messages: buttons, menus and cards keep Slack's own layout** -- in Grayscale (the
default), Dim and Tag, every button and menu inside a muted message was drawn too large. On
a ticket posted by a support app, the menus were 206x36 instead of Slack's 190x28 with their
text cut off, and the overflow button was 46x31 instead of 30x28 and sat 5px too low. They
now have the size and position Slack gives them.

A message that is already one full-width Slack card, like that ticket, also got a second
card drawn around it. It now keeps only its own frame. When a long one is shortened, the
frame is closed with a matching bottom edge, and **Show more** / **Show less** sits under it.

Switching a shortened message from one of these styles to another now measures it again;
before, it kept the cut made for the old style.

Update SlopDrop to get this; there is nothing else to do.
