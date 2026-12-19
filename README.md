# The Ultimate AI Creation Agency

A portable prompt-and-template kit for using Claude as a coordinated AI project agency.

## Files

- `MASTER_PROMPT.md` — the complete master prompt. Paste its contents into Claude Project Instructions, or upload it as project knowledge.
- `templates/PROJECT_RECOVERY_TEMPLATE.md` — reusable handoff template for continuing work in a new chat.
- `README.md` — setup instructions.

## Quick start with Claude Projects

1. Sign in to Claude.
2. Open **Projects** and create a project named **The Ultimate AI Creation Agency**.
3. Open the project instructions and paste the contents of `MASTER_PROMPT.md`, if the instructions field accepts the full text.
4. If it is too long for the instructions field, put a short instruction such as:  
   `Follow the agency operating rules in the uploaded MASTER_PROMPT.md. Treat it as the primary workflow guide.`
5. Upload `MASTER_PROMPT.md` and `templates/PROJECT_RECOVERY_TEMPLATE.md` to the project's knowledge/files area.
6. Start a chat in that project and describe your first idea.

Claude Projects supports project instructions and uploaded project knowledge. Availability and interface labels can change.

## Connect this repository to Claude through GitHub

If GitHub integration is available in your Claude account:

1. Create a GitHub repository and upload the files in this kit.
2. In Claude, open the relevant Project.
3. In the project knowledge area, select **+** and then **GitHub**.
4. Sign in to GitHub if asked.
5. Find the repository or paste its URL.
6. Select `MASTER_PROMPT.md` and `templates/PROJECT_RECOVERY_TEMPLATE.md`.
7. Add them to project knowledge.
8. Use the Sync control after updating the repository.

You can also use Claude chat's **+** menu and **Add from GitHub**, if available.

## Create your GitHub repository

1. Go to https://github.com/new
2. Repository name: `ultimate-ai-creation-agency`
3. Description: `Master prompt and project continuity toolkit for a multi-specialist AI creation agency.`
4. Choose **Public** if you want Claude to access it easily, or **Private** if you prefer restricted access and can authorize Claude's GitHub integration.
5. Select **Add a README file** only if you are creating the repository manually without this kit's README. If uploading these files, avoid creating duplicate files.
6. Create the repository.
7. Choose **Add file → Upload files**.
8. Extract this ZIP on your device, then upload the files and folders inside the extracted directory.
9. Commit the upload.

Do not upload passwords, API keys, wallet seed phrases, private keys, or other secrets.

## Download ZIP from GitHub

Once the repository is uploaded:
1. Open the repository page.
2. Tap **Code**.
3. Select **Download ZIP**.

## Resume projects without starting over

At the end of a work session, tell Claude:

`SAVE SESSION`

Copy the generated recovery package into a safe note or save it as a project recovery file. Keep the actual source code, assets, and project files too.

In a new chat or project, provide the recovery package and required files, then say:

`LOAD SESSION. Continue from the exact next task. Do not rebuild completed work.`

A recovery summary does not contain all source code or assets. Keep those files in GitHub or another safe location and sync the repository when it changes.

## Important limitations

- A prompt cannot expand Claude's context window or guarantee automatic memory across unrelated chats.
- Project knowledge, GitHub synchronization, and recovery files help preserve continuity, but you should still save actual project files.
- Claude's GitHub integration availability and permissions depend on the account and rollout.
- The prompt does not itself create 180 separate AI agents. It instructs Claude to simulate and coordinate specialist roles.
