---
description: Check the connection to your Pinegrap site, or explain how to connect it
---

Check whether the person's Pinegrap site is connected.

1. Look for the Pinegrap site's tools, such as `meta_read` and `guide_read`; the app may show them with a prefix.
2. If they are there, call `meta_read` and tell the person which site is connected (its title and address), its version, and whether the store and Workspace are on. Call `guide_read` with no arguments and list the topics this connection may read.
3. If they are not there, explain how to connect:
   - The address is the site's own web address followed by `/mcp.php`, for example `https://www.example.com/mcp.php`.
   - In Claude and Cowork: Customize, then Connectors, add a custom connector with that address. The site asks the person to sign in and to allow the connection.
   - In Claude Code: this plugin asks for the address when it is enabled; the site then asks the person to sign in.
   - If the address answers "not found", the site does not accept outside applications yet: its administrator turns that on in the panel under Application Access.
