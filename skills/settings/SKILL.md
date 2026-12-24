---
name: settings
description: "Old name of /project-settings. Prints one line, then runs /project-settings."
argument-hint: "[key | key=value | --local key=value]"
user-invocable: true
disable-model-invocation: true
allowed-tools: view_file, find_by_name, grep_search, write_to_file, replace_file_content, run_command, invoke_subagent, ask_question
model: inherit
---

# /settings — old name of /project-settings

Several AI tools keep `/settings` for a command of their own, so this skill is now
`/project-settings`.

1. Print this line exactly, as the first line of your reply:

   /settings is now /project-settings. Running /project-settings.

2. Run the `project-settings` skill with the Skill tool, passing these arguments unchanged
   (none, if this is empty): $ARGUMENTS

Do nothing else here: `/project-settings` does the work.
