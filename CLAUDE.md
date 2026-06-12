\# Plugin Publisher - Project Brief



\## Purpose

This repo is a private cowork plugin marketplace. When a user runs /new-plugin, run the intake process below, generate the plugin files, and open a new PR for admin review.



\## Intake Process

Ask the following questions one at a time. Wait for a complete answer before moving to the next question. Do not list all questions at once.



1. What team or department is this plugin for?
2. What repeated task or workflow does this plugin handle?
3. What does the user provide as input, and what should Claude produce?
4. Are there tools, apps, or files that Claude needs to connect to?
5. Are there standards or company rules that Claude must follow?
6. What should the slash command be called? (e.g /hr:onboarding)



\## Output Structure

Generate the following for each new plugin:



* plugins/\[plugin-name]/plugin.json
* plugins/\[plugin-name]/README.md
* plugins/\[plugin-name]/skills/\[skill-name].md
* plugins/\[plugin-name]/commands/\[command-name].md



\## plugin.json required fields

{

&#x09;"id":"com.scottlogic.\[plugin-name]",

&#x09;"name":"",

&#x09;"description":"",

&#x09;"version": "1.0.0",

&#x09;"author":"",

&#x09;"skills":\["skills/\[skillname].md"],

&#x09;"connectors":\[],

&#x09;"agents":\[],

&#x09;"settings": {

&#x09;	"autoactivate": false,

&#x09;	"scope": \["folder"]

&#x09;}

}



\## Git Workflow

1. Create a branch: plugin/\[plugin-name]
2. Commit all generated files with message "Add plugin: \[plugin-name]"
3. Open a PR to main titled: "New plugin: \[plugin-name]"
4. PR Description must include: purpose, target team, slash command name



\## Review Checklist

Before committing, present these to the user \& get confirmation:

* Does the plugin name clearly describe what it does?
* Is the slash command intuitive for colleagues?
* Are there edge cases the plugin should refuse and escalate to a human?

