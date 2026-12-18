# POC pipeline: pick a model and a prompt on your own data (Microsoft Foundry)

Four candidates (model deployment + prompt) answer the same golden questions **3 times each**.
Foundry scores every answer with the same built-in evaluators and the same judge.
The notebook adds **cost** and **latency**, computes **pass@3 / pass^3** (reliability across trials),
and ranks the candidates **by quality** and **by cost**.

```
poc_pipeline_pass3.ipynb   the pipeline, step by step
data/refund-golden.jsonl   10 expert questions and answers
data/refund-policy.md      the document the agent answers from
prompts/strict.md          prompt variant 1
prompts/baseline.md        prompt variant 2
.env.example               settings template (copy to .env)
```

## Prerequisites

- Python 3.10 or later, VS Code with the **Python** and **Jupyter** extensions
- A Microsoft Foundry project, with the **Azure AI User** (or **Foundry User**) role on it
- In the project: the candidate model deployments and a judge deployment (see step 3)

## Setup

```bash
git clone <this-repo-url>
cd <repo-folder>

python -m venv .venv
# Windows PowerShell:  .venv\Scripts\Activate.ps1
# macOS / Linux:       source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env        # Windows PowerShell: Copy-Item .env.example .env
```

Then open `.env` and fill in:

| Setting | Where to find it |
|---|---|
| `AZURE_TENANT_ID` | Your Entra tenant (for example `contoso.onmicrosoft.com`) |
| `FOUNDRY_PROJECT_ENDPOINT` | Foundry portal › your project › Overview › Endpoint |
| `GPT_JUDGE_DEPLOYMENT` | Name of the deployment that judges the answers |

## Run

1. Open `poc_pipeline_pass3.ipynb` in VS Code.
2. **Select Kernel** (top right) › Python Environments › `.venv`.
3. In step 2, check the `CANDIDATES` list: each `deployment` must exist in your project. Replace the example prices with yours.
4. **Run All**. A browser window opens once to sign in. Step 0 lists the deployments of the project and stops if one is missing.

To rehearse without Azure, set `MOCK = True` in the first code cell: fake answers and scores, same flow.

Results (answers, scores, scoreboard) are saved in `results/<timestamp>/`, which git ignores.

## Troubleshooting

| Problem | Fix |
|---|---|
| PowerShell refuses to run `Activate.ps1` | `Set-ExecutionPolicy -Scope Process Bypass`, then activate again |
| `pip` fails with a long-path or `OSError` on Windows | Create the project outside OneDrive, for example `C:\dev\poc` |
| `No module named ...` in the notebook | The notebook isn't using `.venv`: select the kernel again (Run step 2) |
| `model resources are not found` | A deployment name in `CANDIDATES` or `GPT_JUDGE_DEPLOYMENT` doesn't exist in the project |
| `PermissionDenied` / 403 | Missing role on the Foundry project, or a role added a few minutes ago |
| F1 is very low | Expected: F1 counts identical words, so correct paraphrases score low. It's shown, not counted in quality |
| Before sharing your own fork | Clear the outputs (*Clear All Outputs*): they contain links to your Azure resources |
