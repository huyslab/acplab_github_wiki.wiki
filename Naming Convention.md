# Repository Naming Convention

## Overview

This document establishes the standard naming convention for all repositories in our organization. Consistent naming improves discoverability, clarity, and organization across projects.

## General Rules

1. **All lowercase**: Repository names must be entirely lowercase
2. **Use underscores**: Use underscores (`_`) to separate words, not hyphens or spaces
3. **Be descriptive**: Names should clearly indicate the repository's purpose
4. **Avoid redundancy**: Don't repeat information that's obvious from context

## Repository Categories

### 1. Project-Specific Repositories

For repositories belonging to major projects (e.g., RELMED, PRADAM), use the project name as a **lowercase prefix**:

**Format**: `<project>_<description>`

**Examples**:
- `relmed_task_battery`
- `pradam_analysis_behavior`
- `relmed_pilot9`

### 2. Task Batteries

Repositories containing full task batteries for a project.

**Format**: `<project>_task_battery`

**Examples**:
- `relmed_task_battery`
- `pradam_task_battery`

### 3. Pilot Tasks

Repositories for pilot versions of tasks. Include a version or pilot number.

**Format**: `<project>_<task_name>_pilot<number>`

**Examples**:
- `relmed_vigour_task_pilot1`
- `relmed_control_pilot2`
- `pradam_memory_task_pilot3`

For sub-versions, use decimal notation:

**Examples**:
- `relmed_eeg_pilot2.5_analysis`

### 4. Analysis Repositories

Repositories containing analysis code and scripts.

**Format**: `<project>_analysis_<modality>`

Where modality can be: `behavior`, `eeg`, `meg`, `fmri`, etc.

**Examples**:
- `relmed_analysis_behavior`
- `relmed_analysis_eeg`
- `pradam_analysis_meg`

For analyses spanning multiple modalities or general analyses:
- `relmed_analysis`
- `pradam_analysis`

### 5. Individual/Standalone Tasks

For tasks not part of a major project or standalone experimental paradigms.

**Format**: `<task_name>`

**Examples**:
- `face_morphing`
- `quick_response_task_meg`
- `emotion_graphs_task`

If the task is for a specific modality, include it:

**Examples**:
- `control_eeg_experiment`
- `emotion_graphs_meg`

### 6. Ethics and Administrative

Repositories containing ethics applications, consent forms, or administrative materials.

**Format**: `<project>_ethics` or `ethics_<description>`

**Examples**:
- `relmed_ethics`
- `pradam_ethics`
- `ethics_online_2025`
- `ethics_spoken_esm`

For administrative variants:
- `relmed_trial1_admin`

### 7. Processing and Utilities

Repositories for data processing pipelines or utility scripts.

**Format**: `<project>_<description>_process` or `<tool_name>`

**Examples**:
- `emotion_graphs_task_process`
- `pradam_stream_info`

### 8. Demos and Documentation

**Format**: `<project>_demo` or `<project>_docs`

**Examples**:
- `relmed_demo`
- `pradam_demo`

## Special Cases

### Version Numbers

- For pilots and versioned tasks: Use `pilot<number>` or `v<number>`
- For sub-versions: Use decimal notation (e.g., `pilot2.5`)
- Avoid using dates in repo names unless specifically required

### Multiple Words in Descriptions

Separate all words with underscores:
- ✅ `relmed_vigour_task_pilot`
- ❌ `relmed_vigourtask_pilot`
- ❌ `relmed-vigour-task-pilot`

### Generic/Control Repositories

For generic control experiments or utilities:
- `control`
- `control_eeg_experiment`

## Migration Guide

### Existing repositories with non-standard names

Existing repositories do not need to be renamed immediately, but should be updated when:
- Major refactoring occurs
- Repository is archived and replaced
- Team consensus supports the change

### Common issues to avoid in new repos

❌ **Mixed case**: `PRADAM_Task_Battery`, `EmotionGraphs_MEG`  
✅ **Correct**: `pradam_task_battery`, `emotion_graphs_meg`

❌ **Hyphens**: `PRIMD-tasks`, `schema-analysis`  
✅ **Correct**: `primd_tasks`, `schema_analysis`

❌ **Inconsistent project names**: `prada_stream_info` (should be `pradam`)  
✅ **Correct**: `pradam_stream_info`

❌ **CamelCase**: `longitudinalModel`, `EmotionGraphsTask_Process`  
✅ **Correct**: `longitudinal_model`, `emotion_graphs_task_process`

## Naming Decision Tree

Use this flowchart to determine the correct name for your repository:

```
START: What type of repository are you creating?
│
├─► Is it for ETHICS/ADMIN materials?
│   ├─► Part of a major project (RELMED/PRADAM)?
│   │   └─► Use: <project>_ethics
│   │       Example: relmed_ethics
│   └─► Standalone ethics application?
│       └─► Use: ethics_<description>
│           Example: ethics_online_2025
│
├─► Is it a TASK BATTERY (full collection of tasks)?
│   └─► Use: <project>_task_battery
│       Example: relmed_task_battery
│
├─► Is it a PILOT or versioned task?
│   ├─► Part of a major project?
│   │   └─► Use: <project>_<task_name>_pilot<number>
│   │       Example: relmed_vigour_task_pilot1
│   └─► Standalone pilot?
│       └─► Use: <task_name>_pilot<number>
│           Example: emotion_graphs_pilot2
│
├─► Is it for DATA ANALYSIS?
│   ├─► Specific to one modality (EEG/MEG/behavior)?
│   │   └─► Use: <project>_analysis_<modality>
│   │       Example: relmed_analysis_eeg
│   └─► General or multi-modality analysis?
│       └─► Use: <project>_analysis
│           Example: pradam_analysis
│
├─► Is it a STANDALONE TASK or experiment?
│   ├─► Specific to a modality?
│   │   └─► Use: <task_name>_<modality>
│   │       Example: control_eeg_experiment
│   └─► General task?
│       └─► Use: <task_name>
│           Example: face_morphing
│
├─► Is it a DEMO or DOCUMENTATION?
│   └─► Use: <project>_demo or <project>_docs
│       Example: relmed_demo
│
└─► Is it a PROCESSING PIPELINE or UTILITY?
    └─► Use: <project>_<description>_process or <tool_name>
        Example: pradam_stream_info

FINAL CHECKS:
✓ Everything lowercase?
✓ Words separated by underscores (not hyphens)?
✓ Name is descriptive and clear?
✓ Project name spelled correctly (relmed, pradam, etc.)?

✅ You're ready to create your repo!
```

## Quick Reference

| Type | Format | Example |
|------|--------|---------|
| Task Battery | `<project>_task_battery` | `relmed_task_battery` |
| Pilot Task | `<project>_<task>_pilot<n>` | `relmed_vigour_task_pilot1` |
| Analysis | `<project>_analysis_<modality>` | `relmed_analysis_eeg` |
| Standalone Task | `<task_name>` | `face_morphing` |
| Ethics | `<project>_ethics` | `relmed_ethics` |
| Demo | `<project>_demo` | `pradam_demo` |

## Quick Checklist

Before creating your repository, verify:

- [ ] **All lowercase** - no capital letters anywhere
- [ ] **Underscores only** - no hyphens, no spaces
- [ ] **Project prefix correct** - if applicable (relmed, pradam, etc.)
- [ ] **Category clear** - someone should immediately understand the repo's purpose
- [ ] **Version/pilot number** - included if this is a pilot or versioned task
- [ ] **Modality specified** - if relevant (eeg, meg, behavior, etc.)

---

*Last updated: 2025/10/23*