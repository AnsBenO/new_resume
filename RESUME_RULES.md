# Resume Editing Rules

These rules are permanent and apply to every resume, curriculum vitae, profile, cover-letter, or translated CV source and content in this project.

## Mandatory first step

Any AI assistant or Copilot agent must read this file before modifying any CV or resume source or content. No resume-related edit may begin until these rules have been reviewed.

## Mandatory Instructions Before Editing

1. **Read project rules:** Always read `RESUME_RULES.md` before modifying any resume-related files.
2. **Protect existing work:** Before performing large-scale restructuring, migration, or modifications affecting multiple CVs, check Git status and ensure existing changes are preserved.
3. **Create a rollback point:** Before substantial changes, create a Git commit if the working tree is clean. Otherwise, ask the user to commit or back up existing changes first. Never discard uncommitted user work.
4. **Verify changes:** Compile affected CVs and verify that protected information and existing content remain intact.
5. **Report results:** Summarize modified files, compilation results, and any issues encountered.

## Non-negotiable restrictions

- Never change official certification names, titles, or issuing organizations.
- Never change education names, degree titles, establishment/institution names, or academic titles.
- Never change the owner's email address: `anas-ben-omar@outlook.com`.
- Never invent or exaggerate professional experience, qualifications, or language proficiency.
- Profile-specific adaptation and translation must preserve factual accuracy.

## Protected information

Immutable information includes, at minimum:

- The owner's name and identity details.
- Official certification names, certification titles, and issuing organizations.
- Education names, degree titles, establishments/institutions, academic titles, fields of study, and dates where already established.
- The owner's email address: `anas-ben-omar@outlook.com`.
- Verified professional experience, employer names, job titles, responsibilities, achievements, and dates.
- Verified language proficiency and CEFR levels.

Protected information must remain unchanged unless the owner explicitly authorizes a change. A user request to edit a resume does not itself authorize changes to protected information.

## Editing and verification requirements

- Preserve facts when adapting or translating a resume for a particular role or profile.
- Keep all adaptations clearly grounded in the existing CV source; do not add unsupported skills, experience, credentials, qualifications, achievements, or proficiency levels.
- Before modifying protected information, obtain explicit authorization from the owner and record or confirm the exact replacement text.
- After every modification, verify that protected information remains unchanged from the approved source. This includes certification names and issuers, education names and degree titles, institutions, academic titles, the email address, and all other immutable facts.
- If a requested edit conflicts with these rules, do not apply the edit; report the conflict and ask for explicit authorization rather than guessing or silently changing protected information.
