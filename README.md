<h1 align="center">Pomfort Silverstack - On-Set Footage Backup and Verification for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Pomfort Silverstack - on-set data management, DIT backup software, footage offload, checksum verification</i></p>

<p align="center"><img src="./assets/cover.png" alt="Pomfort Silverstack on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Setup Button</h2>

<p align="center">
  <a href="https://danicet1993.github.io/pomfort-silverstack/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Pomfort Silverstack

Pomfort Silverstack is on-set data management software by Pomfort for DITs and digital imaging technicians. It copies, verifies, and organizes camera footage during film production, with checksum validation, metadata handling, and reporting built around typical on-set workflows.

## Requirements
​
| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Quad-core Intel or AMD | 8-core or higher |
| RAM | 8 GB | 16 GB or more |
| GPU or network | Any DirectX 11 GPU, 1 GbE | Discrete GPU, 10 GbE or Thunderbolt |
| Storage | System drive plus one offload target | Separate SSD cache and redundant targets |
| Product-specific | Licensed Silverstack seat and dongle | Silverstack with Live Grade or Lab options |

## Recipes

### Recipe 1: Create a new library and offload card

Set up a project library and copy a camera card into it.

1. Launch Silverstack and choose File > New Library, then name it for the production.
2. Connect the card reader and wait for the source volume to appear in the Sources panel.
3. Select the card and click Offload, then pick the destination folder on your target drive.
4. Confirm the offload and watch the checksum verification complete in the transfer list.

**Gotcha:** If the source volume mounts read-only or is flagged as a camera card, clear the write-protect switch before copying.

### Recipe 2: Verify checksums after an offload

Confirm that copied clips match the original source byte for byte.
​
1. Open the completed offload in the Transfer panel.
2. Right-click the job and choose Verify.
3. Review the checksum comparison results per clip in the report view.
4. Re-offload any clip that reports a mismatch before formatting the card.

**Gotcha:** Verification compares against checksums computed during copy, so always verify before wiping or reformatting the source card.

### Recipe 3: Add and edit clip metadata

Attach scene, take, and slate data to clips for editorial and dailies.

1. Select one or more clips in the Library view.
2. Open the Metadata inspector on the right side.
3. Fill in Scene, Take, Camera, and Slate fields.
4. Use Apply to All or copy and paste metadata across a selection.

**Gotcha:** Metadata edits live in the library, not in the original media, so export or sync the library to share changes downstream.

### Recipe 4: Build a custom report or PDF
​
Generate a production report for the script supervisor or post house.

1. Choose the clips or folders you want included.
2. Open Reports and select a built-in template such as the offload or clip report.
3. Choose PDF or CSV output and set the destination.
4. Generate and inspect the report before sending it out.

**Gotcha:** Report templates pull fields only when they are populated, so empty metadata columns appear blank rather than prompting you.

### Recipe 5: Back up a library to a second drive

Keep a redundant copy of the project library and media.

1. Go to Library > Backup or use the project's backup command.
2. Select the destination drive and confirm enough free space is available.
3. Start the backup and let it complete without disconnecting the target.
4. Mount the backup once to confirm the library opens correctly.

**Gotcha:** A library backup copies catalog data, not the camera originals, so back up the media folders separately.

### Recipe 6: Export a look or sync to post

Hand off graded looks or clip references to editorial.

1. Select the clips or grade you want to export.
2. Open the Export menu and choose the format your post pipeline expects.
3. Set the output folder and any naming or resolution options.
4. Run the export and confirm the files land in the target folder.
​
**Gotcha:** Round-trip formats depend on matching clip names exactly, so avoid renaming clips after the export is generated.

## FAQ

### Can Silverstack run on a laptop without a dedicated GPU?

Yes, a laptop with integrated graphics can run Silverstack for offload and metadata work, but heavy playback and grading benefit from a discrete GPU.

### Does Silverstack copy from RED, ARRI, and Sony cards?

Yes, Silverstack supports common cinema camera formats and card structures from RED, ARRI, Sony, and similar manufacturers alongside generic media.

### Can I use a dongle license on more than one Windows machine?

A dongle travels with you, but only one machine can use the license at a time, so plan around shared workstations.

### What happens if a transfer is interrupted?

The job stays in the transfer queue with an incomplete status, and you can restart the offload from the source card without losing already verified clips.

## Notes

Pomfort Silverstack is a product of Pomfort GmbH. Windows, RED, ARRI, and Sony are trademarks of their respective owners. Feature names and menu paths follow current Silverstack releases and may differ between versions.

<!-- m:15ffb5e344 -->
