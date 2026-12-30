# Jan / DeepSeek local voice export

**Release:** v1.0 | 30 December 2026

This directory is the stable distribution point for current writing instructions. The rest of the repository is the working source and calibration history. Download only the three files below for local AI use.

| File | Install in Jan | Purpose |
| --- | --- | --- |
| [VOICE_CORE.md](VOICE_CORE.md) | Assistant instructions | Compact permanent voice and routing rules |
| [LINKEDIN_VOICE.md](LINKEDIN_VOICE.md) | Project files | Calibrated professional networking and reference examples |
| [CORRESPONDENCE_VOICE.md](CORRESPONDENCE_VOICE.md) | Project files | Email and messages; provisional where not directly calibrated |

## One-time setup

1. Download these three files (GitHub file page > Download raw file, or save the raw view).
2. In Jan Desktop, Settings > Assistants > +. Name it Personal Voice and paste the full text of VOICE_CORE.md into its instructions.
3. Create a Project named Personal Voice, assign this assistant to it, and add the two reference files using the Files panel.
4. Choose your existing DeepSeek API model in a new project conversation. Ask for the relevant reference explicitly if retrieval is uncertain.

No GitHub MCP or additional API key is required. The Markdown files are model-neutral text, not API services. Jan uses the existing DeepSeek API connection to transmit the system instructions and retrieved context. A local file is not automatically visible to the model unless Jan includes it in the request.

## Updating

- Keep filenames and this directory path stable.
- Review new user edits and A/B choices against existing source material; distinguish explicitly approved, inferred, and provisional preferences.
- Update the affected source profile and the corresponding export together. Do not copy every raw conversation into the permanent prompt.
- Include a release/version and date here; preserve Git history. Do not change unrelated files.
- Keep the core concise. Put task-specific rules and representative examples in the relevant reference file. Remove duplication, not meaningful distinctions.
- Publish only user-approved, non-sensitive reusable style signals. This repository is public; do not commit actual private correspondence, contact lists, confidential work details or credentials.
- Approval of a draft is not approval to publish a new universal preference. Apply the evidence hierarchy in the core.
- After an update, download the changed files, replace the local copies, replace assistant instructions if the core changed, and remove old project references before uploading replacements. Start a fresh conversation to avoid old context. No automatic synchronisation is assumed.

## Download / API

Raw Markdown files are available at:
- https://raw.githubusercontent.com/shayanhaider-pdf/my-humanized-voice/main/jan/VOICE_CORE.md
- https://raw.githubusercontent.com/shayanhaider-pdf/my-humanized-voice/main/jan/LINKEDIN_VOICE.md
- https://raw.githubusercontent.com/shayanhaider-pdf/my-humanized-voice/main/jan/CORRESPONDENCE_VOICE.md

For programmatic sync, a local downloader can request these URLs, or the GitHub Contents API at https://api.github.com/repos/shayanhaider-pdf/my-humanized-voice/contents/jan. Fetch only during an explicit update, not inside ordinary DeepSeek conversations.

Jan documentation: https://docs.jan.ai/desktop/assistants and https://docs.jan.ai/desktop/projects.
