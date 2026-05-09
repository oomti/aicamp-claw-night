# slides/assets/

Drop images here. The deck has placeholder boxes that show you the
filename it expects — replace the `.img-placeholder` div in `index.html`
with a `<figure><img src="assets/<name>.png">…</figure>` block when an
image is in place.

> **Use the agents to populate this folder.** The VM is the central
> command platform — set Hermes (and one or two others) loose with the
> task list below, then `scp` the results back here. This is itself a
> demo of the talk's thesis: the harness layer is where the evening
> moves the needle, and a slide deck is one valid output.
>
> Suggested research prompt:
> *"Find a public-domain or CC-licensed chart showing frontier vs
> open-weights LLM performance from 2023 to 2026. Prefer Stanford AI
> Index, Epoch AI, or Hugging Face leaderboards. Save as PNG, ≤2 MB,
> with the source URL written into a sibling .source.txt file."*

## Images the deck currently has slots for

| Slide | Filename                | What                                                      |
|-------|-------------------------|-----------------------------------------------------------|
| 10    | `scaling-curve.png`     | Frontier vs open-weights model performance over time.    |

## Suggested additional slots (add when you find good ones)

| Where it fits      | Filename                  | What it would show                                       |
|--------------------|---------------------------|----------------------------------------------------------|
| Slide 4 (productivity) | `unit-of-work.png`     | Optional — a meme/illustration of "AI as compiler".      |
| Slide 7 (MCP)      | `mcp-arch.png`            | The MCP architecture diagram from modelcontextprotocol.io. |
| Slide 8 (security) | `agent-as-employee.png`   | An org-chart showing the agent slotted between user and infra. |
| Slide 9 (landscape)| `landscape-quadrant.png`  | A 2×2: capital intensity × layer openness, plotting the players. |
| Slide 12 (rig)     | `vm-screenshot.png`       | Real screenshot of three Cline tabs side-by-side.        |

## Where to source

- **Stanford AI Index 2025** — charts in the public report PDF: <https://aiindex.stanford.edu>
- **Epoch AI** — interactive scaling/compute charts: <https://epoch.ai>
- **MCP architecture diagram** — <https://modelcontextprotocol.io/docs/concepts/architecture>
- **SWE-bench leaderboard** — <https://swebench.com>
- **Your own screenshots** — the rig running. Worth taking the night before.

## Sizing

The deck is sized for 1080p projection. Keep images under 2 MB each.
PNG for diagrams, JPG for photos.

## Replacing a placeholder

Find this in `index.html`:

```html
<div class="img-placeholder">
  <span>📈 &nbsp; Add a chart here:&nbsp; <code>slides/assets/scaling-curve.png</code><br/>
  <span class="xs">e.g. Epoch AI / Stanford AI Index — frontier vs open weights performance over time</span></span>
</div>
```

Replace with:

```html
<img src="assets/scaling-curve.png" alt="Scaling curve" />
```

(The `<figure>` and `<figcaption>` around it stay as they are.)
