# Entre acordes

A music chatbot built as a team project for an artificial intelligence course. Ask about a rock and metal catalog through local data queries, Prolog, or Google Gemini backed by SQLite.

**[Open the app](https://entre-acordes-ia.onrender.com)** · **[Final report (PDF)](output/pdf/Informe_Entre_Acordes.pdf)** · **[Report source](evaluacion/INFORME.md)**

## Tech stack

Python 3.10+, SQLite, SWI-Prolog, and Google Gemini.

## Features

- Browse a catalog of 93 artists, 109 albums, and 97 songs.
- **Data:** Query SQLite without an internet connection or an API key.
- **Prolog:** Query facts and rules. This mode requires [SWI-Prolog](https://www.swi-prolog.org/Download.html) on `PATH` or configured via `SWIPL_PATH`.
- **Gemini:** The model interprets the question, Python validates and queries SQLite, and Gemini writes an answer based on the results. This mode requires an API key and internet access.
- View the underlying query, evidence, and response time. Questions are independent; the chatbot does not keep conversation history.

The web comparison uses the same expanded catalog across engines. The first submission is preserved in `main.pl` and `conocimiento.pl`.

## Quick start

From the repository root, run the local web app with Python 3.10 or newer. No extra Python packages are required to start the server.

```powershell
python -m chatbot.servidor
```

Open **http://127.0.0.1:8000**. On Windows, you can also run `py -3 -m chatbot.servidor`. Stop the server with `Ctrl+C`.

To enable Gemini, copy `.env.example` to `.env`, set `GEMINI_API_KEY` and `GEMINI_MODEL`, then restart the server. Use a model available to your account. Get a key from [Google AI Studio](https://aistudio.google.com/apikey). Keep `.env` out of Git; the key stays on the server. For Render, set the variables in the service, as shown in [the deployment guide](PUBLICAR.md).

For song queries in Data or Prolog mode, put the title in quotation marks.

## Project structure

| Path | Purpose |
| --- | --- |
| `chatbot/` | Service, local server, web routes, Prolog queries, and interface. |
| `entrega2/` | Catalog, SQLite database, generated facts, and data utilities. |
| `tests/` | Catalog, engine, and web tests. |
| `evaluacion/` | The 20 evaluation questions, comparison, and report source. |
| `output/pdf/` | Final PDF report. |
| `main.pl`, `conocimiento.pl` | Original first submission. |
| `Dockerfile`, `render.yaml` | Deployment configuration. |

## Tests

```powershell
python -m unittest discover -s tests -v
```

The HTTP tests start and stop a temporary local server. The live Gemini check is skipped by default; mocked responses test validation and grounding without spending API quota.

To record a new evaluation with live responses:

```powershell
python -m chatbot.evaluar --llm
python -m chatbot.comparar
```

This can use up to 40 Gemini requests, with eight-second pauses between questions. Without `--llm`, only local modes are evaluated. The output JSON files stay local and are overwritten on each evaluation, so keep copies if you need to compare runs. See [the comparison](evaluacion/COMPARACION.md) and the final report.

## Catalog maintenance

Edit `entrega2/catalogo.json`, preserve the sources, and run:

```powershell
python -m entrega2.verificar
```

This rebuilds SQLite and Prolog facts, compares rows, and runs dataset checks. Edit the source catalog, not generated files. For a course demo, you can edit an existing artist and its source; validation keeps the catalog at 93 artists. See [the catalog guide](entrega2/README.md).

The catalog is partial: a missing tag is not evidence that a label does not apply. Similarity uses shared genres and origin, not proof of musical influence. The report documents quota errors and the repeated question after the Gemini prompt was adjusted. The final results were not evaluated on unseen questions.

To regenerate the PDF, install `reportlab` and run `python -m evaluacion.generar_informe`. That dependency is only needed for report generation.
