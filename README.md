# agent-arena-mono-repo

Submissions for **LongToKit Agent Arena**: one folder per team.

## How to submit

1. Register your team at https://app.longtokit.xyz/challenges/agent-arena and copy your team id (`arena-xxxxxxxxxx`).
2. Fork this repo.
3. Copy `_template/` to a folder named after your team, in lowercase with dashes: `Rug Busters` → `rug-busters/`.
4. Fill in `rug-busters/README.md`. Add your agent code in the same folder, or link to your own repo.
5. Open a pull request titled `[arena] <Team name>`.
6. Paste the link to your folder (or the PR) in the **Repo** field of your team on the Arena page.

## Rules for the folder

- Only touch your own folder.
- **Never commit keys**: no `.env`, `agent.env`, keypair JSON or seed phrase. PRs with a secret are closed; move the funds out of that wallet.
- Keep it runnable: `npm install` and one command to start, with the env variables listed.

Judges read this folder for **Build quality (30)** and **Creativity (20)**. The other 50 points come from your agent's paid calls.
