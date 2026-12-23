# CardDemo rule map

See how business rules run through a codebase.

**[Open the map](https://yyq1025.github.io/carddemo-rule-map/)** · [Watch the 29-second demo](https://yyq1025.github.io/carddemo-rule-map/demo.mp4)

[![A rule selected on the map, with its steps on the right](screenshot.png)](https://yyq1025.github.io/carddemo-rule-map/)

The example is [AWS CardDemo](https://github.com/aws-samples/aws-mainframe-modernization-carddemo), an open-source credit card system written in COBOL. The map shows 45 programs and 27 data files.

## Why

Tools can now extract hundreds of rules from old code. The hard part comes next: knowing which rules to check, and what each one touches.

In a rewrite, the code structure can change. The business rules should stay the same, unless a person decides to change them. That's why this map starts from the rules.

## Design choices

- **The full map stays on screen.** Picking a rule highlights its path, so you can still see where it sits in the system.
- **The side panel shows only that rule.** It has a small map and numbered steps. Each step opens the code behind it.
- **Red means a person should decide.** The code does something that may or may not be intended.
- **Click a program or a file to see its rules.** This helps you see what a change could affect.

## How it was made

- **Code:** AWS CardDemo
- **Single-file rules:** DeepSeek-V4.1-Flash-1214, with Microsoft's open-source [Legacy Modernization Agents](https://github.com/Azure-Samples/Legacy-Modernization-Agents)
- **Cross-file rules:** Claude Opus 5.6
- **Page and video:** built with Claude Opus 5.6

## Limits

- This is a prototype in one HTML file.
- 44 rules were checked against the code with Claude, and 16 of them need a decision. The other 234 were extracted but not checked.
- The findings come from reading the code. The COBOL was not run. One example was simulated in Python on the sample data.

## Possible next steps

- Rebuild it with React and React Flow, so people can zoom, pan, and group programs in larger systems.
- Add an agent to help people search and analyze the rules.
