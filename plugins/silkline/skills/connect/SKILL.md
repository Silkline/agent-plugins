---
name: connect
description: Checks that Claude is connected to Silkline and helps the user sign in. Use when the user asks whether Silkline is connected, wants to sign in to Silkline, or a Silkline tool fails because the user is not signed in.
---

# Connect to Silkline

1. Call the Silkline `get_current_user` tool. If it answers, say Silkline is
   connected, who is signed in, and which organization Claude acts in. If it
   reports no organization, pass on its note: the user signs in again and
   chooses one.
2. If the Silkline tools are missing or the server needs authentication, tell
   the user how to sign in where they are using Claude:
   - In the Claude app (chat or Cowork): open **Customize > Plugins**, open
     the Silkline plugin, and connect Silkline under **Connectors**. On a Team
     or Enterprise plan, an Owner may need to add the connector for the
     organization first.
   - In Claude Code: run `/mcp`, choose `plugin:silkline:silkline`, and sign
     in.

   Either way, signing in opens Silkline's login page in the browser, and a
   user in several organizations chooses one there.

3. If sign-in succeeds but the server refuses the user, say so plainly and
   quote the server's message. Don't retry.
