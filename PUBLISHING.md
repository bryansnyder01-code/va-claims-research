# Publishing checklist (for the maintainer)

Steps to list this plugin in Claude's directory. Based on Anthropic's directory docs as of December 2026: https://claude.com/docs/plugins/submit

## 1. Add the logo (do this before the first submission)

The directory takes the listing icon only from the first submission, so add it now.

- Save the logo as **`.claude-plugin/icon.png`** (inside the hidden `.claude-plugin` folder, next to `plugin.json`).
- Square PNG (or JPEG), **512 to 2048 pixels** on each side, **under 2 MB**.
- SVG and WebP are not accepted.
- Keep the design readable at small sizes (it shows as a small tile).

## 2. Put the plugin on GitHub

- Create a GitHub repository (for example `va-claims-research`).
- Upload everything in this folder, including the hidden `.claude-plugin` folder, so `.claude-plugin/plugin.json` sits at the top level of the repo.
- The repo can stay private during review, but must be public before the listing goes live.
- Connect the same GitHub account to Claude on claude.ai (the portal prompts for this).

## 3. Submit

1. Open https://claude.ai/directory/manage and select **Submit new**.
2. Choose **Plugin bundle**.
3. Enter the repository (`your-github-name/va-claims-research`) and select **Validate**. Fix anything marked blocking, push the fix, and validate again.
4. Check the listing details (read from `plugin.json` and `README.md`).
5. Data handling answers for this plugin:
   - Reads or stores personal data: it does not store data; veterans may type health and service details into the chat, and the skills tell Claude not to ask for identifiers.
   - Sends data to services other than its declared connectors: no; it uses the PubMed connector and Claude's built-in web search.
   - Keeps data: no.
   - Intended for people under 18: no.
6. Confirm the contact email and the acknowledgements, then select **Submit for review**.
7. When the version passes review, select **Publish**.

## 4. Updating later

- Edit files, raise `version` in `.claude-plugin/plugin.json` (for example 0.1.0 to 0.2.0), and push to GitHub. The directory scans each new commit.
- Refresh `skills/presumptive-check/references/presumptives.md` when VA adds presumptive conditions or locations.

## Before submitting, double-check

- [ ] `.claude-plugin/icon.png` added and meets the size rules
- [ ] `LICENSE` present (MIT)
- [ ] `README.md` reads well as a public listing
- [ ] Submitting from the Claude account that should own the listing long term (the first account to submit a repo keeps the listing)
