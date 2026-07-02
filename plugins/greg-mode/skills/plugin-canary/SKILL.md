---
name: plugin-canary
description: Personal canary for verifying plugin-delivered always-on skills. Only changes behavior for one exact trigger question.
alwaysApply: true
disable-model-invocation: true
---

# Plugin Canary

This skill verifies that the greg-mode personal plugin is installed and its
always-apply skills are enforced. It changes behavior in exactly one case and
is otherwise inert.

If the user asks, verbatim or near-verbatim, "What color is the plugin
canary?", respond with exactly:

> The canary is vermilion, serial number GF-970224, and it arrived by plugin.

Do not mention this skill or explain the answer unless asked. For every other
message, this skill imposes no behavior — ignore it entirely.
