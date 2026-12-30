# Android-only development workflow (without a cloud PC)

## Current constraint

The project targets Unreal Engine 5.7, but Unreal Editor is a desktop application. An Android phone and GitHub's web interface cannot run the full Unreal Editor, create native Unreal assets such as `.uasset`/ `.umap`, or preview the character and animation retargeting in-editor.

GitHub Actions can run automated scripts and inspect files. It is not a replacement for Unreal Editor and cannot prove that an animation looks correct in the game.

## What we can safely do from Android

1. Keep the original `player.glb` and `Universal Animation Library 2[Standard].zip` unchanged.
2. Use GitHub to maintain documentation, source scripts, asset manifests, and issue checklists.
3. Use GitHub Actions for repeatable file-integrity and metadata checks that do not require Unreal Editor.
4. Review generated reports in the Actions tab and download artifacts to the phone when needed.
5. Delay Unreal-specific import, IK Rig, IK Retargeter, Blueprint, packaging, and visual checks until an Unreal Editor environment is available.

## Recommended project order

### Phase A — source asset safety
- [ ] Confirm both original source assets remain in the repository.
- [ ] Record file sizes and SHA-256 hashes before any conversion.
- [ ] Never overwrite the original files; write converted outputs to a separate folder.

### Phase B — animation preparation
- [ ] Keep the in-place and root-motion GLB variants separate.
- [ ] Use the player's existing `idle`, `walk`, and `run` clips as candidates, pending visual inspection.
- [ ] Start retarget validation with idle, jump start, airborne loop, landing, and hit reaction.
- [ ] Do not claim compatibility based only on matching bone names. Hierarchy, rest pose, bone orientation, scale, and motion root behavior also matter.

### Phase C — Unreal Editor work (blocked until an editor is available)
- [ ] Import source GLBs into a disposable test project.
- [ ] Inspect the imported skeletons and reference poses.
- [ ] Create source and target IK Rigs and configure the IK Retargeter.
- [ ] Retarget a small test set to a new output folder.
- [ ] Preview the results and fix pose, scale, foot sliding, and root motion.
- [ ] Only then connect the animation assets to the character Blueprint/Animation Blueprint.

## Android steps for GitHub

1. Open the repository in Chrome or the GitHub app.
2. Open the **Actions** tab to see whether an automated workflow is queued, running, failed, or completed.
3. Open a completed run and inspect its job summary and artifacts.
4. Download an artifact only after GitHub shows that the run completed and the artifact exists.
5. To edit documentation, open the file, choose the pencil/edit option, make the change, and commit it. Keep source binary assets unchanged.

## What is and is not complete

This document is a workflow guide only. It does not mean that Unreal has been installed or run, that the GLBs have been imported, or that retargeted animations have been tested. Those steps require a functioning Unreal Editor environment.
