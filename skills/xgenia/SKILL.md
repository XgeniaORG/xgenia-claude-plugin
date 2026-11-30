---
name: xgenia
description: How to build and change a game in the XGENIA editor with the xgenia tools. Use whenever the user asks to make, change, test or export a slot or casino game in XGENIA, or mentions their XGENIA project.
---

# Working in XGENIA

XGENIA builds slot and casino games as node graphs. The `xgenia` tools act on the game that is open in the
user's XGENIA editor, live: the user talks to you here and watches the game change there.

## Before anything else

Call `playbook()` once per conversation, before any other work. It returns XGENIA's working method (starting a
game, making art, building, verifying) and this user's own rules and taste. Follow it over anything here.

## Rules that always hold

- **A new game is a new project.** Use `project_new({ name })`. Never build over the game that is open, and
  never switch games unless the user asks.
- **The tools act on whichever game is open now.** If you have been away, call `project_list` before changing
  anything.
- **Art is made and cut by XGENIA's `image` tool.** Never crop, tile or edit pictures yourself, and never with
  shell tools.
- **Look before you call it done.** Take a screenshot (`take_screenshot`) and run `playtest()`. Say plainly what
  does not look good yet.
- **Never drive the XGENIA app by clicking its windows.** Use the tools.
- **A tool that answers STILL RUNNING gives a job id.** Collect it with `job_result`; do not call the tool
  again.

## If the tools are missing or refuse

- No `xgenia` tools: the plugin's MCP key is missing or wrong. The user sets it in `/plugin` (XGENIA →
  configure). The key comes from the XGENIA editor: the Claude button in the chat panel, then
  "Copy key for the Claude plugin".
- The tools answer but nothing happens: the XGENIA editor must be open and signed in, with a project open.
