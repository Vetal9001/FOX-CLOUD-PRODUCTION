# Install DARK TRACE Visual Research Skill on Claude (iPhone)

## What this Skill does
- Research documentary photographs, archives, maps and documents.
- Inspect rights statements for each individual asset.
- Classify assets CLEAR / CONDITIONAL / BLOCKED.
- Keep provenance and attribution records.
- Design richer investigative scenes with meaningful photographs, maps, paper details, pins, tape, red thread, desk props and depth.
- Preserve DARK TRACE INK NOIR — RED ACCENT and NOCT canon.

It does not grant access to paid archives, bypass licenses, or prove automatically that a photograph is legally reusable.

## Download the ZIP from GitHub
1. Open https://github.com/Vetal9001/FOX-CLOUD-PRODUCTION
2. Open the Actions tab.
3. Open the latest successful run named Package DARK TRACE Visual Research Skill.
4. Under Artifacts, download DARK_TRACE_Visual_Research_Skill.
5. The downloaded artifact contains DARK_TRACE_Visual_Research_Skill.zip.

If there is no successful run yet, open the workflow and choose Run workflow, or wait for the next push to the Skill folder.

## Add it to Claude
1. Ensure Code execution and file creation is enabled in Claude Settings > Capabilities.
2. Open Claude Plugins / claude.ai/plugins, or the Skills list.
3. Choose Add > Upload plugin and upload the ZIP.
4. If the interface shows Customize > Skills, use + > Create skill > Upload a skill.
5. Enable DARK TRACE Visual Research after upload.

Mobile note: upload controls can differ by app version. If the iPhone app does not expose a ZIP upload picker, open claude.ai/plugins in Safari and request the desktop website, or use the file-attachment flow in a Claude chat if available. Do not treat the Skill as installed until it appears in the Skills list and can be invoked.

## Live acceptance test
After enabling, send Claude the prompts in examples/test-prompts.md. Verify that:
- uncertain image rights are not marked CLEAR;
- original source pages and exact license statements are provided;
- scene micro-details are story-relevant and do not clutter the frame;
- generated reconstructions are never presented as genuine archival photos;
- NOCT follows PHANTOM / T1 VELVET / T2 PLUSH.

## Source of truth
The editable source lives in .claude/skills/dark-trace-visual-research/.
The GitHub copy is version-controlled source. The copy uploaded to Claude is a deployed snapshot. After future GitHub changes, rebuild and re-upload the ZIP.
