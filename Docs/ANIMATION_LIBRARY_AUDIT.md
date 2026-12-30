# Animation library inspection workflow

The original archive `Universal Animation Library 2[Standard].zip` is kept unchanged at the repository root.

The GitHub Actions workflow at `.github/workflows/inspect-animation-library.yml`:
1. Checks out the repository.
2. Tests ZIP integrity.
3. Counts files and groups them by extension.
4. Writes a complete archive member listing to a Markdown report.
5. Uploads that report as the `animation-library-inspection` workflow artifact.

This workflow only inventories archive contents. It does not extract or import animations into Unreal, does not prove skeleton compatibility with `player.glb`, and does not create Unreal animation assets.

After the workflow completes, download its artifact from the repository's Actions tab. The next compatibility step is to inspect representative animation files and compare their rig/bone hierarchy with the player's 53-joint skeleton.
