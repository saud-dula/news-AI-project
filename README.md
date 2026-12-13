# NewsCheck AI — LIAR research demo

A static, offline browser app based on your original NewsCheck UI, now trained on the supplied LIAR fact-check dataset. Runs on GitHub Pages: **no backend, API key, Python runtime, or external network request is needed for inference**. Your input stays in your browser.

> **Important:** This is not a fact-checking system. LIAR contains short English statements, largely US political claims from around 2017, not complete news articles, Hindi text, or current events. Predictions are language-pattern labels, not verified truth, source checks, or probabilities of truth. Independently verify claims before relying on them.
>
> The supplied LIAR README says the dataset is for **research purposes only** and original sources retain copyright. Check those terms and obtain any required rights before making a public repository, sharing the dataset or trained model, or using it outside research. No additional dataset license is implied here.

## Data, labels and results

LIAR has six ratings, not binary news labels. For this binary demo:

- **FAKE-leaning**: `pants-fire`, `false`, `barely-true`
- **REAL-leaning**: `half-true`, `mostly-true`, `true`

This mapping is an implementation choice: **half-true is not fully true**, and neither binary output establishes whether a claim is factual. Only the statement text (column 3) is used. No speaker history or other metadata is used.

Original provided splits contain 10,269 training, 1,284 validation, and 1,283 test statements (12,836 total). We choose smoothing and minimum document frequency using training/validation only, then retrain on train + validation (**11,553** statements). The untouched test set contains 1,283 statements. It scores **789/1,283 = 61.5% accuracy** on the binary mapping. Selected settings: Multinomial Naive Bayes, alpha 1.0, minimum document frequency 3. During parameter selection, the train-only model scored 800/1,284 = 62.3% on validation; the final model was then refitted with validation data and this selection score is not an independent final-model evaluation.

Exact statement text overlap exists across the supplied splits: 5 unique statements in train/validation, 4 in train/test, and 0 in validation/test (case-insensitive, whitespace-trimmed). Thus the test is held out as rows, but not perfectly independent at the statement level. Accuracy is specific to this dataset, mapping and split; performance on real-world news, other languages or future claims may differ substantially. Full counts and confusion matrices: [`model/metrics.json`](model/metrics.json).

Dataset attribution: William Yang Wang, “Liar, Liar Pants on Fire”: A New Benchmark Dataset for Fake News Detection, ACL 2017. See [`data/LIAR_README.txt`](data/LIAR_README.txt) for the supplied description and restrictions.

## Use locally

Unzip and open `index.html` directly in a modern browser. Keep `model.js` next to `index.html`. Type a short English political claim and click **Analyze claim**. The bar shows known-word coverage, not confidence. Low vocabulary coverage is not reliable.

## Deploy with Vercel

This project is a **static browser app**, not a Python web server. `vercel.json` explicitly selects the “Other” framework, skips dependency installation, runs a small static build, and publishes only `public/`. The build copies `index.html` and `model.js` into that output folder. This avoids Vercel interpreting the training script or `requirements.txt` as a Python application (the cause of the `PYTHON_ENTRYPOINT_NOT_FOUND` deployment error). The `.vercelignore` file also keeps the LIAR TSV data and training files out of the deployment.

1. Upload/push the contents of this project folder to the GitHub repository root. Confirm `vercel.json`, `scripts/build_static.sh`, `index.html`, and `model.js` are at the expected paths.
2. In Vercel, import or open the repository and set the **Root Directory** to the folder containing `vercel.json` (usually `.`).
3. Commit and push these deployment files, then redeploy from the latest commit. Vercel should use the settings in `vercel.json`; no Python runtime, API, or external packages are required.
4. Open the deployment URL and test the homepage, **Analyze claim**, **Clear**, sample inputs, and the browser console. The deployed output contains only the page and model assets.

If the same error remains, check Vercel **Settings → Build and Deployment → Framework Preset** is “Other” and **Root Directory** points to this project root; also ensure the latest commit containing `vercel.json` is the one being deployed. Do not set a Python build command or point the root directory at `source/`.

## Publish with GitHub Pages

1. After checking dataset/model sharing rights, create a GitHub repository and upload the **contents** of this folder (not an enclosing folder). `index.html` and `model.js` must be at the repository root. You can omit `data/` when publishing only the website, subject to rights; keep it locally to retrain.
2. In the repository, open **Settings → Pages → Build and deployment**. Set **Source** to **Deploy from a branch**, select `main` and `/ (root)`, then save.
3. Wait for GitHub to show the site URL in Pages settings. Open the URL; no server or build command is required. GitHub Pages is a public website; do not publish private inputs.

## Retrain and reproduce

Requires Python 3.9 or newer; no pip packages. Keep the three provided headerless TSV files at `data/train.tsv`, `data/valid.tsv`, `data/test.tsv`.

```bash
python source/train.py
```

The script validates the expected 14-column format, tries 12 parameter combinations on the validation set, retrains the selected model on train + validation and evaluates once on the held-out test rows. It writes `model.js` and `model/metrics.json` deterministically. The UI's displayed dataset size and descriptions are written for this supplied dataset; update them manually if you change the data.

## Project structure

- `index.html` — original standalone design, adapted for the new model
- `model.js` — trained model weights loaded locally by the website
- `source/train.py` — dependency-free reproducible training and evaluation
- `model/metrics.json` — validation selection results, held-out test metrics, overlap counts
- `vercel.json`, `scripts/build_static.sh` — static Vercel deployment configuration and build
- `.vercelignore` — excludes the research dataset and training-only files from deployment
- `data/*.tsv` — supplied LIAR data; research-only terms apply
- `data/LIAR_README.txt` — original supplied dataset README

The original unrelated Windows text-to-speech packages have been removed; they are not needed for this static website or training.
