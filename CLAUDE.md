# HealthLLM — Claude Context

Medical LLM leaderboard. Next.js frontend, Supabase backend, Python eval pipeline.
Repo: `devankit01/healthllm` | Deployed: Netlify

---

## Key Files

| File | Purpose |
|------|---------|
| `scripts/run_evals.py` | Main eval runner (Ollama / MLX / OpenAI backends) |
| `evals/utils/parsing.py` | Canonical parser — strict + lenient modes |
| `data/results/*.json` | Per-model eval results |
| `data/health-models.json` | Model catalog (825 models) |
| `data/health-datasets.json` | Dataset catalog |
| `types/index.ts` | EvalResult TypeScript type |
| `components/LeaderboardClient.tsx` | Leaderboard table UI |
| `app/leaderboard/[model_id]/page.tsx` | Model detail page |
| `app/methodology/page.tsx` | Methodology / caveats page |
| `.env.local` | Supabase keys (local only, never commit) |

---

## Eval Commands

```bash
# Standard run (100 samples)
python3 scripts/run_evals.py llama3.2:1b

# Smoke test first (always do this)
python3 scripts/run_evals.py llama3.2:1b --samples 5

# Reasoning models (DeepSeek-R1 etc.)
python3 scripts/run_evals.py deepseek-r1:7b --strip-thinking --samples 5

# OpenAI-compatible backend (Groq / Colibri / OpenAI)
python3 scripts/run_evals.py deepseek-r1-distill-llama-70b \
  --backend openai \
  --api-base https://api.groq.com/openai/v1 \
  --api-key gsk_...

# Push saved result to Supabase (after eval)
export $(cat .env.local | grep -v '^#' | xargs)
python3 scripts/run_evals.py llama3.2:1b --push-only

# Push multiple results
for model in llama3.1:8b llama3.2:1b gemma3:4b qwen2.5:7b; do
  python3 scripts/run_evals.py $model --push-only
done

# Kill Ollama to free memory
pkill -f "llama-server" && pkill -f "ollama serve"
```

---

## Parser (strict vs lenient)

All MCQ evals compute both modes:
- **lenient** = strip `<think>` blocks + last-letter fallback → used for `health_score`
- **strict** = explicit answer pattern only → stored in `scores_strict`
- Both visible on model detail page with gain indicator

clinical_reasoning typically gains 8–21pts with lenient parsing across models.

---

## Current Results (re-run Dec 2026 with new parser)

| Model | Health | Notes |
|-------|--------|-------|
| llama3.1:8b | 56.0% | clinical +20pt lenient |
| gemma3:4b | 49.5% | 100% parse, strict=lenient |
| qwen2.5:7b | 49.3% | 100% parse |
| llama3.2:1b | 38.6% | clinical +8pt |
| mistral-nemo:12b | 45.7% | clinical +21pt |
| deepseek-r1:7b | 16.3% | ⚠ OLD — needs full re-run with --strip-thinking |

---

## Pending

1. **DeepSeek-R1 full run** — smoke test passed. Run overnight: `python3 scripts/run_evals.py deepseek-r1:7b --strip-thinking`
2. **Groq API key** — free at console.groq.com → eval `deepseek-r1-distill-llama-70b` in ~5 min instead of 4hrs
3. **Qwen base vs fine-tune** — `qwen2.5:7b` done; need proper Qwen2.5 medical fine-tune
4. **Reply to LinkedIn** — Hossein, Aashish, Bart, Camille
5. **LinkedIn post** — strict vs lenient numbers side-by-side

---

## Infrastructure

**Backends**
- Ollama (default) — `localhost:11434`
- MLX — Apple Silicon, via `--backend mlx`
- OpenAI-compatible — Groq / Colibri / OpenAI via `--backend openai --api-base URL --api-key KEY`

**Colibri** (large MoE models locally)
- Installed: `~/MyStuff/colibri`
- Models: `~/colibri-models/`
- Start: `cd ~/MyStuff/colibri && bash start-here.sh --model inkling2-mini-iq2`
- API: `localhost:8000/v1`

**Deploy**
- Netlify via GitHub Actions (`deploy.yml`)
- Secrets needed in **Repository secrets** (not Environments): `NETLIFY_AUTH_TOKEN`, `NETLIFY_SITE_ID`

**Supabase**
- Keys in `.env.local`
- After any eval re-run, push with `--push-only`

---

## Catalog

- 825 models, auto-synced weekly from HuggingFace via `auto/catalog-sync-*` PRs
- LingSante-3.1-flash added manually (560B MoE, MIT, Ant Group — HF only, can't eval locally)
- Contamination warning on methodology page names MedQA USMLE + PubHealth as high-risk splits
