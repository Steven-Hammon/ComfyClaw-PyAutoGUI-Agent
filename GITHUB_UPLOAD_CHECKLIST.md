# GitHub Upload Checklist

Use this before the first GitHub upload.

## Required

- [x] Add the full assembled workflow export:
  `workflows/PyAutoGUI_Agent_Full_Workflow.json`
- [x] Add the full assembled lean workflow export:
  `workflows/PyAutoGUI_Agent_Full_Workflow.lean.json`
- [ ] Confirm the full workflow root path node points to the local
  `Agent_files` directory on the target machine.
- [ ] Confirm the README lists the required custom nodes:
  [Steven-Hammon/ComfyClaw](https://github.com/Steven-Hammon/ComfyClaw)
- [ ] Confirm the module exports are the latest round-tripped versions:
  `module1_workflow.lean.json` through `module14_workflow.lean.json`
- [ ] Confirm all workflow JSON files parse correctly.
- [ ] Confirm all workflow JSON files are UTF-8 without BOM.
- [ ] Confirm required media is staged:
  `Agent_files/media/current/Current.png`
  `Agent_files/media/pyautogui_assets/`
- [ ] Confirm README images are staged:
  `assets/ComfyClaw-PyAutoGUI-Agent-Banner.png`
  `PyAutoGUI-Agent-Screenshot.jpg`
- [ ] Confirm extra runtime screenshots are not staged.
- [ ] Confirm logs and downloads are not staged:
  `Agent_files/logs/`, `Agent_files/Workspace/Downloads/`
- [ ] Confirm local build notes and draft helper scripts are not staged:
  `Workflow_Outlines/`, `tools/`
- [x] Choose a license: MIT.
- [x] Keep the workflow cleaner/compiler in a separate repository.

## Suggested Repository Name

```text
ComfyClaw-PyAutoGUI-Agent
```

Other reasonable options:

```text
ComfyClaw-Agent
ComfyClaw-Desktop-Agent
ComfyClaw-Autonomous-PyAutoGUI-Agent
```

I prefer `ComfyClaw-PyAutoGUI-Agent` because it says exactly what the project is
without making claims beyond the current implementation.

## Suggested GitHub Description

```text
Prototype ComfyUI/ComfyClaw PyAutoGUI desktop agent workflow with memory, planning, and long-term recall.
```

## Suggested GitHub Topics

```text
comfyui
comfyclaw
pyautogui
agent
workflow
local-llm
memory
automation
prototype
```
