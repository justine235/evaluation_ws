# Decision model vs. LLM judge

Demo 4 of the LLM evaluation workshop. The same refund-agent answers are scored by two judges in Microsoft Foundry:

- a **chat LLM judge** (for example `gpt-5.2`), which writes a reason;
- **Microsoft-Decision-1**, a decision model that returns a probability per answer, faster and cheaper, without a reason.

Then a custom yes/no check, **"is the refund answer compliant with the policy?"**, is asked to both, and the results are compared with a human label.

## What's in the folder

```
decision-vs-llm-judge/
├── decision_vs_llm_judge.ipynb   the demo, step by step, with speaker notes
├── data/
│   ├── refund-policy.md          the (fictional) Contoso refund policy
│   └── refund-cases.jsonl        8 agent answers labelled by a human
├── requirements.txt
├── .env.example                  copy to .env and fill in
└── .gitignore                    keeps .env and .venv out of git
```

## Prerequisites

- A Microsoft Foundry resource with two deployments: a chat model for the GPT judge, and **Microsoft-Decision-1**.
- Your account has the **Foundry User** role on the **Foundry resource** (a role on the project alone isn't enough for the decision judge).
- Not available for network-isolated (VNet) projects in this preview.
- Python 3.10 or later, and VS Code with the Python and Jupyter extensions.

## Setup

> **Windows: clone this repo outside OneDrive** (for example `C:\dev`). A virtual environment inside OneDrive breaks: paths too long, files locked or left in the cloud.

```powershell
git clone <your-repo-url> C:\dev\decision-vs-llm-judge
cd C:\dev\decision-vs-llm-judge
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
copy .env.example .env
```

On macOS or Linux: `python3 -m venv .venv`, `.venv/bin/pip install -r requirements.txt`, `cp .env.example .env`.

Then fill in `.env`:

| Variable | Value |
|---|---|
| `FOUNDRY_RESOURCE_ENDPOINT` | Resource endpoint, `https://<resource>.services.ai.azure.com` (not the project endpoint) |
| `GPT_JUDGE_DEPLOYMENT` | Name of the chat model deployment used as LLM judge |
| `GPT_IS_REASONING` | `true` for gpt-5.x and o-series, `false` for gpt-4.x |
| `DECISION_DEPLOYMENT` | Name of the Microsoft-Decision-1 deployment |
| `AZURE_TENANT_ID` | Your Entra tenant, for example `contoso.onmicrosoft.com` |

## Run

1. Open `demo4` itself as the folder in VS Code so the notebook runs alongside `.env`.
2. Open `decision_vs_llm_judge.ipynb`, then **Select Kernel › Python Environments › .venv**.
3. Run the cells from the top. The configuration cell loads `.env`, checks all five settings, then signs in (a browser opens if needed). Existing environment variables take precedence over `.env`. Set `GPT_IS_REASONING` to `true` or `false`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `No module named ...` | The notebook isn't on `.venv`: select the kernel again, then **Restart** |
| Kernel fails to start (`pyzmq`, `ipykernel`) | Recreate `.venv` outside OneDrive and reinstall the requirements |
| `Set ... in .env or the environment` | Fill in every setting from `.env.example`, replace placeholders, and run from the `demo4` folder |
| 401 or 403 on the decision judge | Add **Foundry User** on the Foundry resource for your account |
| `response_format` error on the GPT judge | The judge deployment doesn't support JSON mode: use another chat model |
