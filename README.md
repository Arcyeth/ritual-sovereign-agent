<div align="center">

# ◈ Ritual Sovereign Agent

**Deploy autonomous AI agents on Ritual Chain**

[![Chain](https://img.shields.io/badge/Chain-Ritual_1979-8b5cf6?style=for-the-badge&logo=ethereum&logoColor=white)](https://explorer.ritualfoundation.org)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

*Sovereign agents run on-chain, execute inside a TEE, and deliver results via async callbacks.*

</div>

---

## ◦ What is this?

A sovereign agent is an autonomous LLM agent that lives **on Ritual Chain**. You deploy a deterministic *harness* contract via the factory, fund it with RITUAL, and the on-chain scheduler wakes it on a fixed block interval ("heartbeat"). Each heartbeat, a TEE executor node decrypts your secrets, runs the LLM, executes the agent's task, and delivers the result back on-chain — writing the conversation/output to a HuggingFace dataset.

Once funded and armed, it runs **without your machine being online**. Your wallet only pays gas + funding.

---

## ◦ Quick Start (CLI)

```bash
git clone https://github.com/Arcyeth/ritual-sovereign-agent.git
cd ritual-sovereign-agent

python3 -m venv venv
source venv/bin/activate            # Windows: venv\Scripts\activate
pip install web3 eciespy eth_abi

cp .env.example .env                 # then edit .env with your values
python3 scripts/deploy.py
```

> **Windows note:** run with `PYTHONUTF8=1 python scripts/deploy.py` — the scripts print emoji and crash under the default cp1252 console encoding.

On success the script prints your harness address and an explorer link. The agent appears under the `sovereign` list at **[explorer.ritualfoundation.org/agents](https://explorer.ritualfoundation.org/agents)**.

---

## ◦ LLM Providers

### Native (recommended — no API key)

Runs on-chain via the Ritual precompile. Set `LLM_PROVIDER=native` in `.env`.

| Model | Notes |
|-------|-------|
| `zai-org/GLM-4.7-FP8` | Default — fast, efficient |
| `meta-llama/Llama-3.3-70B-Instruct` | High-quality reasoning |
| `Qwen/Qwen3-32B` | Strong multilingual |
| `deepseek-ai/DeepSeek-R1` | Deep reasoning chain |

### External (bring your own key)

| Provider | Get key | Default model |
|----------|---------|---------------|
| OpenRouter | [openrouter.ai/keys](https://openrouter.ai/keys) | `google/gemini-2.5-flash` |
| OpenAI | [platform.openai.com](https://platform.openai.com/api-keys) | `gpt-4o-mini` |
| Anthropic | [console.anthropic.com](https://console.anthropic.com/settings/keys) | `claude-sonnet-4-5-20250929` |
| Gemini | [aistudio.google.com](https://aistudio.google.com/apikey) | `gemini-2.5-flash` |

> Only the API key + provider name are ECIES-encrypted to the TEE. A custom OpenAI-compatible **base URL is not supported** — the params have no base-URL field.

---

## ◦ HuggingFace Setup (required)

The agent persists its conversation history and artifacts to a HuggingFace dataset.

1. Create an account at [huggingface.co](https://huggingface.co)
2. Settings → Access Tokens → [create a token with **Write** access](https://huggingface.co/settings/tokens) *(read-only will not work)*
3. [Create a dataset](https://huggingface.co/new-dataset), e.g. `yourname/agent-data`
4. Put the token in `HF_TOKEN` and the `user/repo` id in `HF_REPO_ID`

---

## ◦ Environment Variables

| Variable | Required | Default | Description |
|----------|:--------:|---------|-------------|
| `PRIVATE_KEY` | ✅ | — | EOA private key (0x-prefixed). Use a burner. |
| `RPC_URL` | | `https://rpc.ritualfoundation.org` | Ritual RPC endpoint |
| `HF_TOKEN` | ✅ | — | HuggingFace **write** token |
| `HF_REPO_ID` | ✅ | — | Dataset repo, `user/repo` format |
| `LLM_PROVIDER` | | `native` | `native` / `openrouter` / `openai` / `anthropic` / `gemini` |
| `MODEL` | | per-provider default | LLM model id |
| `*_API_KEY` | if not native | — | `OPENROUTER_API_KEY` / `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` / `GEMINI_API_KEY` |
| `AGENT_PROMPT` | | `templates/default-prompt.txt` | The agent's task prompt |
| `SALT` | | `my-sovereign-agent` | Unique salt → deterministic harness address (change per agent) |
| `CLI_TYPE` | | `6` | Harness runtime (5 = crush, 6 = zeroclaw) |
| `FREQUENCY` | | `2000` | Blocks between heartbeats (~0.35s/block) |
| `WINDOW_NUM_CALLS` | | `5` | Calls per rolling window |
| `ROLLOVER_THRESHOLD_BPS` | | `5000` | When to schedule the next window (bps, 5000 = 50%) |
| `FUND_AMOUNT` | | `0.1` | RITUAL deposited into the harness wallet |
| `MAX_TURNS` | | `50` | **Max LLM turns per heartbeat — the main cost lever (see below)** |

> Constraints: `FREQUENCY × WINDOW_NUM_CALLS ≤ 10,000` (scheduler `MAX_LIFESPAN`). The fund lock is **hardcoded to 7,400,000 blocks (~30 days)** in `deploy.py`; `LOCK_DURATION` in `.env.example` is currently not read.

---

## ◦ Funding & Cost ⚠️

**This is the part that trips everyone up.** The cost of a single heartbeat scales with `MAX_TURNS`, which defaults to **50**. With external LLMs and 50 turns, **one heartbeat can cost ~0.49 RITUAL** — so a 0.5 RITUAL deposit funds roughly *one* run before the agent goes idle.

To make funding last, **lower `MAX_TURNS` before deploying:**

| `MAX_TURNS` | ~Cost / heartbeat | ~0.5 RITUAL lasts |
|:-----------:|:-----------------:|:-----------------:|
| 50 (default) | ~0.49 RITUAL | ~1 heartbeat |
| 8 | ~0.09 RITUAL | ~5–6 heartbeats |

Also keep the deploy tx affordable: the RPC pre-flight reserves `value + gas_limit × maxFeePerGas`. `deploy.py` uses **5 gwei** `maxFeePerGas` so a 0.5-funded wallet can cover both deposit and gas. (At 20 gwei the reservation jumps to ~0.6 RITUAL and `configureFundAndStart` fails on a thinly funded wallet.)

`deploy.py` is **idempotent** — if `deployHarness` already succeeded it skips straight to `configureFundAndStart` on re-run.

---

## ◦ Managing an Agent

```bash
# Check on-chain status (balance, schedule, last run)
python3 scripts/check-status.py --harness <harness_addr> --owner <owner_addr>

# Stop, reconfigure, and/or re-fund an existing agent
python3 scripts/reconfigure.py
```

> On Windows prefix with `PYTHONUTF8=1`. If your shell sandboxes outbound network, disable it for these scripts — they make RPC calls.

The explorer may show the harness as an **"Unverified contract"** — this is expected and harmless. It's Ritual *protocol* code deployed by the factory; source verification is cosmetic and **not** required for the `/agents` listing.

---

## ◦ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  SovereignAgentFactory                    │
│  predictHarness(user, salt) → harness address            │
│  deployHarness(salt) → deploys deterministic proxy        │
└───────────────┬─────────────────────────────────────────┘
                │
                ▼
┌─────────────────────────────────────────────────────────┐
│                    Harness (Proxy)                        │
│  configureFundAndStart(params, schedule, rolling, lock)  │
│  restart() / stop()                                      │
│  ┌─────────────────────────────────────────────────┐    │
│  │            RitualWallet (0x532F…)                │    │
│  │  depositFor(user, lockDuration)                  │    │
│  └─────────────────────────────────────────────────┘    │
└───────────────┬─────────────────────────────────────────┘
                │  scheduler heartbeat (every FREQUENCY blocks)
                ▼
┌─────────────────────────────────────────────────────────┐
│                   TEE Executor Node                      │
│  1. Decrypt secrets (ECIES)                              │
│  2. Run LLM inference (Ritual precompile / external)     │
│  3. Execute agent logic (up to MAX_TURNS)               │
│  4. onSovereignAgentResult callback + write HF dataset  │
└─────────────────────────────────────────────────────────┘
```

---

## ◦ Contracts (Ritual Chain, id 1979)

| Contract | Address |
|----------|---------|
| SovereignAgentFactory | [`0x9dC4…f304`](https://explorer.ritualfoundation.org/address/0x9dC4C054e53bCc4Ce0A0Ff09E890A7a8e817f304) |
| Registry | [`0x9644…f47F`](https://explorer.ritualfoundation.org/address/0x9644e8562cE0Fe12b4deeC4163c064A8862Bf47F) |
| Tracker | [`0xC069…AEF5`](https://explorer.ritualfoundation.org/address/0xC069FFCa0389f44eCA2C626e55491b0ab045AEF5) |
| RitualWallet | [`0x532F…3948`](https://explorer.ritualfoundation.org/address/0x532F0dF0896F353d8C3DD8cc134e8129DA2a3948) |

---

## ◦ Block Time Reference

Ritual Chain — **~350 ms block time**

| Duration | Blocks | Duration | Blocks |
|----------|--------|----------|--------|
| 2 hours | 20,571 | 7 days | 1,728,000 |
| 6 hours | 61,714 | 15 days | 3,702,857 |
| 12 hours | 123,429 | 30 days | 7,405,714 |
| 1 day | 246,857 | 3 months | 22,217,143 |
| 3 days | 740,571 | 6 months | 44,434,286 |

---

## ◦ Project Structure

```
ritual-sovereign-agent/
├── deployer/
│   ├── index.html              # Browser deployer UI
│   └── api/
│       ├── encode.py           # ECIES encryption + ABI encoding
│       └── requirements.txt
├── scripts/
│   ├── deploy.py               # Full deploy pipeline (predict → deploy → fund → start)
│   ├── check-status.py         # On-chain status check
│   └── reconfigure.py          # Stop / reconfigure / re-fund
├── templates/
│   ├── default-prompt.txt
│   ├── market-monitor.txt
│   └── research-agent.txt
├── references/
│   └── factory-harness-deployment.md   # Low-level deployment internals
├── .env.example
└── README.md
```

For the low-level deployment mechanics (the 23-field params, ECIES nonce, gas pitfalls), see [references/factory-harness-deployment.md](references/factory-harness-deployment.md).

---

<div align="center">

**Built on Ritual Testnet**

</div>
