# Social Media Sentiment Analysis for Transportation Departments 🚦

**Goal:** Understand how the public feels about transportation agencies by analyzing posts from X (Twitter).
**Pipeline:** **Collect** (developer account) → **Preprocess** (clean & normalize) → **Analyze** (VADER, TextBlob, Hugging Face) → **Visualize** (bar, line, pie).

---

## 1) Collecting Tweets with a Twitter/X Developer Account

**Why this matters:** Using the official API ensures lawful, repeatable data access with metadata (time, language, engagement counts) that’s crucial for trend analysis.

**Steps I followed**

1. **Get credentials**

* Sign in at the X Developer Platform and create a **Project** and **App**.
* Generate a **Bearer Token** (and, if needed, API key/secret).
* Store the token securely (never hard-code it in notebooks).

2. **Decide what to collect**

* **Accounts**: Transportation agencies (e.g., TxDOTHouston, ArizonaDOT, SFMTA\_Muni, VTA, MyFDOT, Metrolink, LADOT, ChicagoDOT).
* **Time window**: Recent 7–30 days (depends on access tier).
* **Filter rules**: `from:<handle>`; exclude retweets/replies if you want original agency messaging; `lang:en` for English only.

3. **Choose essential fields**

* `text`, `created_at`, `lang`, and public metrics (`retweet_count`, `reply_count`, `like_count`, `quote_count`).
* Keep the dataset lean to respect privacy and platform ToS.

4. **Rate limits & hygiene**

* Respect rate limits; paginate politely.
* Log when/what you collected (date range, accounts, filters) for reproducibility.

**Result:** A single table (CSV/XLSX) with one row per tweet and consistent columns.

---

## 2) Preprocessing (Clean & Normalize)

**Why this matters:** Tweets are noisy. Careful normalization improves model quality and makes charts meaningful.

**Steps I followed**

1. **De-duplication & filtering**

* Remove duplicate texts and exact retweets if present.
* Keep English content (`lang` starts with `en`) to avoid cross-language drift.

2. **Text normalization**

* **Lowercase** everything (reduces vocabulary size).
* **Strip URLs** (they rarely carry sentiment).
* **Remove @mentions** (avoid bias toward users).
* **Handle hashtags**: keep the words (e.g., `#ServiceAlert` → `servicealert`) so they contribute to meaning.
* **Emoji to words**: map 🙂/😡 to short textual descriptions (emojis are strong sentiment signals).
* **Trim punctuation & extra spaces** for cleaner tokens.

3. **Meaning-preserving fixes**

* **Contractions**: “don’t” → “do not” (helps VADER/TextBlob parse negation).
* **Very short texts**: drop if fewer than 3 characters.
* Optional: **lemmatization** and **stop-word** removal (use sparingly in sentiment tasks—intensifiers like *very* carry signal).

4. **Time features**

* Convert `created_at` to your timezone.
* Derive `date`/`hour` columns for trend charts.

**Output:** A clean column `Cleaned_Text` aligned with original metadata.

---

## 3) Sentiment Analysis (VADER, TextBlob, Hugging Face)

**Why three approaches?**

* **VADER**: rule/lexicon-based, built for social media; fast and interpretable.
* **TextBlob**: another lexicon view; good sanity check with polarity and subjectivity.
* **Hugging Face (Transformer)**: data-driven, usually most accurate on Twitter.

**Steps I followed**

### A) VADER

* Compute the **compound score** in $-1, 1$.
* Thresholds used widely in practice:

  * **≥ +0.05 → positive**, **≤ −0.05 → negative**, otherwise **neutral**.
* Strengths: handles emojis, all-caps, exclamation emphasis; very fast.
* Caveats: sarcasm, topic slang, and domain drift can fool it.

### B) TextBlob

* Uses a polarity score $-1, 1$ and subjectivity $0, 1$.
* Thresholds: **> +0.05 → positive**, **< −0.05 → negative**, otherwise **neutral**.
* Strengths: simple, quick baseline.
* Caveats: can be conservative on short, informal texts.

### C) Hugging Face (Twitter RoBERTa)

* Model: **`cardiffnlp/twitter-roberta-base-sentiment-latest`** (trained on tweets).
* Returns **negative / neutral / positive** with probabilities.
* Advantages: captures context, slang, and negation better than lexicons.
* Caveats: still challenged by sarcasm or domain shifts (e.g., highly technical service alerts).

### (Optional) Comparison & Ensemble

* If you have **ground-truth labels**, compare models with **precision/recall/F1** and a confusion matrix.
* If not labeled, report distribution and confidence (e.g., proportion of predictions with probability ≥0.7).
* Simple ensemble: **majority vote** across VADER/TextBlob/HF, or **HF when confidence is high**, fall back to lexicons when it’s low.

**Output columns I keep:**

* `vader`, `textblob`, `hf` (each one of: negative/neutral/positive)
* Optional: `hf_prob_negative`, `hf_prob_neutral`, `hf_prob_positive` for confidence.

---

## 4) Visualizations (Bar, Line, Pie) — with Interpretation

**Why these three:** They answer *what’s the overall mood*, *how it changes over time*, and *what share each class holds*—perfect for technical and executive audiences.

### A) Bar chart — “What’s the overall distribution?”

* **What I plot:** Counts (or % of total) for **negative**, **neutral**, **positive** (usually using the HF model).
* **Variations:** One bar per **agency** (stacked or grouped) to compare departments.
* **Read it like this:** A larger negative bar signals more complaints; revisit messaging or service around those dates.

### B) Line chart — “How does sentiment move over time?”

* **What I plot:** **Daily** (or weekly) counts per sentiment, or the **% negative** per day.
* **Smoothing:** 3- or 7-day moving average reduces noisy spikes.
* **Read it like this:** Spikes in negative coincide with incidents (service disruptions, safety events). Drops after comms fixes indicate recovery.

### C) Pie chart — “Share of sentiments at a glance”

* **What I plot:** Overall % share of negative/neutral/positive for a chosen period or agency.
* **Use case:** Executive summaries, press briefings, or benchmarking across agencies.
* **Caution:** Pies hide time dynamics—pair with the line chart for real insight.

**Good practices I follow**

* Label every axis and legend clearly (class names, date range, total N).
* Use **counts and percentages** so non-technical readers see scale and proportion.
* Keep colors consistent across all charts (e.g., negative = same color everywhere).
* Save figures with descriptive names and dates for traceability.

---

## What This Delivers

* A **repeatable, ethical pipeline** for measuring public sentiment around transportation agencies.
* **Three sentiment perspectives** (lexicon ×2 and transformer) so results aren’t one-model fragile.
* **Actionable visuals** that show both the big picture and the time-based story.
* Clear documentation so others can reproduce or extend the work (e.g., topic modeling, complaint keyword mining).

---

## Ethics & Data Use

* Collected via the **official API** in line with platform **ToS**.
* Stored only necessary fields; examples anonymized.
* Acknowledge limitations (sarcasm, topic drift, class imbalance). Results guide decisions but don’t replace them.

---

## Contact

**Prakash Mangireddygari** — NLP/ML
**LinkedIn** : www.linkedin.com/in/prakash-mangireddygari-8973a8195
**Email**: mangireddygariprakash@gmail.com

