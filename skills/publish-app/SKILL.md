---
name: publish-app
description: Publish the App in the current folder to the person's Auftrieb installation, or update one already there. Use when the person asks to publish, deploy, share or put online an App on Auftrieb.
---

# Publish an App to Auftrieb

The Auftrieb tools act as the signed-in person, with their permissions, and every step is in
their company's audit log.

1. If no Auftrieb tools are available, tell the person to type `/mcp`, pick `plugin:auftrieb:auftrieb` and
   sign in with their company account, then start again.
2. Call `platform_overview` and read `me_conventions` before changing code for the App.
3. Run the App locally first when you can, and let the person look at it.
4. For a new App, create it from this folder with `apps_createFromCode` (`fromFolder`). For an
   App that already exists, push with the git access `apps_gitAccess` gives.
5. Deploy to Test with `apps_deploy`, wait with `apps_deployment` until it has finished, check it
   with `apps_probe`, and give the person the Test address.
6. Make it Live with `apps_promote` only when the person asks for it. Some steps ask the person
   for a yes through Claude Code; tell them a question is coming and pass on the answer.

On a failure, read the diagnosis in the tool's answer first and the log second.
