# Assignment 1 – Detecting Scientific Conflicts with Prompting

Engineering with Generative AI, Winter Semester 2026/27.

A local LLM (Qwen3 8B via Ollama) reads the abstracts of two clinical trials that disagree and returns JSON with the
`conflicting_claim`, `conflict_type` and `explanation`. Two prompting strategies are compared against hand-written gold labels.

## Paper pairs (oncology, drug treatments)

| Pair | Topic | Paper A | Paper B |
|---|---|---|---|
| 1 | Atezolizumab in metastatic triple-negative breast cancer | IMpassion130 final OS analysis (Emens et al., 2021) | IMpassion131 (Miles et al., 2021) |
| 2 | Docetaxel + hormone therapy in metastatic prostate cancer | CHAARTED (Sweeney et al., 2015) | GETUG-AFU 15 (Gravis et al., 2013) |
| 3 | Cetuximab + oxaliplatin chemotherapy in metastatic colorectal cancer | OPUS (Bokemeyer et al., 2009) | MRC COIN (Maughan et al., 2011) |

## Repository layout

```
pairs/pairN/
    pairN.json              gold label (reference answer)
    pairN_abstracts.json    model input: bibliographic data + both abstracts
    pairN-a.pdf, pairN-b.pdf
prompts/
    system.txt              role + the six conflict-type definitions (shared)
    cot.txt                 strategy 1: chain of thought (one call)
    chain_step1.txt         strategy 2: prompt chain, step 1 (extract facts per paper)
    chain_step2.txt         strategy 2: prompt chain, step 2 (compare summaries)
outputs/
    pairN_cot.json          final answer, chain of thought (incl. reasoning)
    pairN_chain.json        final answer, prompt chain
    pairN_chain_step1_a/b.json   intermediate summaries of the prompt chain
assignment.ipynb            runs both strategies on all pairs
results.csv                 manual evaluation against the gold labels
```

## Setup

1. Install Ollama: https://ollama.com/download
2. Download the model:
   ```
   ollama pull qwen3:8b
   ```
3. Create a Python environment and install the dependencies (using [uv](https://docs.astral.sh/uv/)):
   ```
   uv venv
   .venv\Scripts\activate          # Windows  (macOS/Linux: source .venv/bin/activate)
   uv pip install -r requirements.txt
   ```
   Without uv: `python -m venv .venv`, activate it, then `pip install -r requirements.txt`.

## Reproduce the outputs

1. Make sure Ollama is running (`ollama list` shows `qwen3:8b`).
2. Open `assignment.ipynb` in VS Code or Jupyter and select the `.venv` kernel.
3. Run all cells. The JSON outputs are written to `outputs/`.

Settings: model `qwen3:8b`, temperature 0, seed 42, thinking mode off. The output format is enforced with a JSON schema
(Ollama structured outputs), so every answer is valid JSON with an allowed `conflict_type`.
Runtime on a laptop CPU/GPU: roughly 1–3 minutes per call, about 20–30 minutes for all runs.

## Evaluation

`results.csv` compares each output with the gold label: conflict type (correct / wrong), conflicting claim
(correct / partly / wrong) and explanation quality (manual score 1–5).

---

# Assignment 2 – Grounding Conflict Detection with RAG

Same pairs, gold labels and LLM. The model now reads passages retrieved from the full papers and cites them. Code, results
and report are in one notebook: [`../ex2/assignment2.ipynb`](../ex2/assignment2.ipynb).

Pipeline: PyMuPDF → 1000-character chunks with paper, section and page → `nomic-embed-text` → `sqlite-vec` (in memory) →
top 5 passages per paper → `qwen3:8b` with the chain-of-thought prompt of Assignment 1 and a citation rule.
Improvement tested: top 10 instead of top 5.

To run it:

1. `ollama pull qwen3:8b` and `ollama pull nomic-embed-text`
2. `pip install pymupdf sqlite-vec ollama pydantic pandas ipykernel`
3. Open `ex2/assignment2.ipynb` and run all cells (about 2 minutes on a laptop GPU). The notebook reads the papers, gold labels and
   prompts from `ex1/`, so keep both folders next to each other.
