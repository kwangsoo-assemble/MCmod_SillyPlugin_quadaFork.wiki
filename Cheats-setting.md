# Cheats setting

This fork relaxes the cheat gate.

Upstream enables cheat-like features, such as movement and physics control, only in some cases.
These are operator permission, creative mode, singleplayer, or a server MOTD opt-in.

This fork drops those opt-in conditions.
It checks only the client setting `CHEATS`, which is on by default.

The server MOTD opt-out marker (`§!§s§i§l§l§y§p§l§u§g§i§n`) still always turns them off.
A server that wants to block them puts that marker in its MOTD.
