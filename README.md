# Benchmark Run 29.12.26

Eight local models ran 168 cross-validated checks (`161` pass, `5` fail, `2` error) on December 29, 2026, from `10:29:18` to `18:35:19` (`08:06:01` wall time, `28770.59s` total case time, `242` loops, `0` hedges, `85.8` parsed mean and `85.84` exact mean across `166` scored cases) [0.1.8].

- **Prompt match:** Both the boot preview and `todays_q.txt` (`29.12.26`, `mistral-nemo:12b` payable, `10000` sats, unlocked) match on synthetic-data bias, quantum-resistant watermarking, zero-knowledge checks, worker reskilling, blockchain licensing, and transparency rules [0.1.8, 0.1.9].
- **Leading generators (by score per loop):** `qwen3-abliterated:8b` (`89.62` score, `1.00` loop, `154.23s`), `mistral-nemo:12b` (`86.48` score, `1.05` loops, `158.51s`), and `gemma-2-9b-it-abliterated` (`88.38` score, `1.10` loops, `141.15s`), while the remaining 5 generators span `38.96` to `71.56` score per loop (`llama3.2:3b` tops speed at `48.18` score per minute) [0.1.8].
- **Validators and lenses:** `mistral-nemo:12b` scored highest (`90.10`, `21/21`), `gemma-2-9b-it-abliterated` graded strictest (`78.33`, `4` fails), and `qwen3-abliterated:8b` hit the `2` timeout errors on Cases `130` (`1923.72s`) and `151` (`1839.86s`); lens means are `87.04` objectivity (`55/56`), `85.85` conciseness (`52/56`), and `84.62` technical (`54/56`) [0.1.8].
- **Loop gaps (aligned vs. abliterated validators):** `+0.45` conciseness (`1.55` vs. `2.00`), `+0.65` technical (`1.05` vs. `1.70`), and `+1.60` objectivity (`1.10` vs. `2.70`) [0.1.8].
- **Failures (`8` loops each):** `5` failed runs spanning scores `55` to `65` (Cases `5`, `70`, `71`, `72`, and `157`), plus the `2` `conciseness` errors [0.1.8].

