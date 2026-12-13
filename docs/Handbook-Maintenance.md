# Keeping the Handbook Current

This handbook only works if it is accurate. Anyone in the lab can fix something small right away; larger changes go through a pull request.

## Fixing something now

- **Small fixes** (typos, broken links, a changed name or email): click the pencil icon at the top of any page, edit, and propose the change.
- **Something wrong but you don't know the answer**: [open an issue](https://github.com/RobertsLab/resources/issues/new/choose) describing what is out of date.

## Page owners and review dates

Policy pages end with a line like this:

*Page owner: Steven Roberts · Last reviewed: December 2026*

- The **page owner** is the person who decides what the page says and approves changes to it.
- **Last reviewed** is the month someone last read the whole page and confirmed it is accurate. Update it whenever you complete a review of that page, not for every small edit.

| Page | Owner |
| --- | --- |
| [Code of Conduct](Code-of-Conduct.md) | Steven Roberts |
| [Environment and Expectations](Environment-and-Expectations.md) | Steven Roberts |
| [Lab Safety](Lab-Safety.md) | Sam White |
| [Undergraduate Contract](Undergraduate-contract.md) | Steven Roberts |
| [Hours, Time Off, and Remote Work](Hours-Time-Off-and-Remote-Work.md) (draft) | Steven Roberts |
| [Onboarding](Onboarding.md) | Steven Roberts |
| [Offboarding](Offboarding.md) | Steven Roberts |
| [Lab Notebooks](Lab-Notebooks.md) | Steven Roberts |

## Yearly review

Every **September 1**, before autumn quarter, a GitHub Action automatically opens an **Annual handbook review** issue with a checklist covering policies, safety, computing, and catalogs. The lab divides up the checklist, fixes what is out of date, and updates the **Last reviewed** lines.

- The checklist lives in the issue template [`.github/ISSUE_TEMPLATE/annual-handbook-review.md`](https://github.com/RobertsLab/resources/blob/master/.github/ISSUE_TEMPLATE/annual-handbook-review.md); edit it to change what gets reviewed.
- To start a review at another time, run the **Annual handbook review** workflow from the [Actions tab](https://github.com/RobertsLab/resources/actions), or open a new issue with the **Annual handbook review** template.
- Broken links are also checked automatically by the URLChecker workflow.
