# Final Presentation Guide — Griev.AI.ance

**When:** Monday, November 30, during class. **Length:** 10 minutes, then 2–3 minutes of questions
(±1 minute is not penalized, so aim for 9:30–10:30). **Slides due:** before class on Nov 30; one
upload per team.

This is the *content* for the deck: what goes on each slide, which figure to use, and what to
say. **The team's working deck is [GrievAIance_Final_Presentation.pptx](GrievAIance_Final_Presentation.pptx)**:
16 slides with speaker notes on every slide and no backup section (v2: the team's edits, plus a
clustering slide and a worked demo example). It's a normal editable PowerPoint, built on a theme
with layouts and sections, so fonts and colors change in one place. The instructor penalizes
AI-generated slides, so rework it before Nov 30: reword the slides and notes in your own words,
rearrange layouts the way you'd present them, and don't run it through slide generators
(Copilot/Designer, Gamma, Canva Magic Design, Google "Help me create"). To edit it together, keep
one shared copy in OneDrive (PowerPoint co-editing) or Google Drive (open with Google Slides)
instead of emailing versions. All figures are in [figures/](figures/); they are plots of our own
results, from our notebooks and [make_slide_figures.py](make_slide_figures.py).

## Grading checklist (from the announcement)

| Points | Requirement | Where it is covered |
|---|---|---|
| 2 | 10 min ± 1, then 2–3 min Q&A | timing column below; rehearse with a timer |
| 3 | Original slides, **high-contrast** (dark text on white) | design rules below |
| 3 | Must include: problem/motivation · methods/algorithms · dataset · results **compared with baselines** · future directions | slides 2, 5, 3–4, 6–14, 15 |
| 3 | Clarity, delivery, professionalism | rehearse twice end to end; clean handoffs between speakers |
| 2 | Answering questions | Q&A bank at the bottom |

## Design rules

- White background, black or dark-blue text. No dark themes, no text over photos, no light gray text.
- Titles 32 pt or larger, body text 24 pt or larger. Keep it to 3–5 short bullets per slide; the
  details go in what you say.
- One main figure per slide, as large as possible. The figures already have white backgrounds and
  large labels.
- Slide numbers on every slide (helps with questions: "can you go back to slide 8?").
- Write the numbers you say on the slide (0.784, 0.695, 7×) so the audience can follow.
- Put "Data: CFPB Consumer Complaint Database (archived Aug 15, 2026)" in small text on the
  dataset slide.

## Slide-by-slide plan (about 10:20 total)

Speakers are labeled S1/S2/S3; each has about 3:25. Times are estimated from the speaker notes read
at about 150 words per minute (the "about X seconds" labels inside the notes run a little long).
Swap the assignments as you like.

| # | Slide | Time | Speaker | Figure |
|---|---|---|---|---|
| 1 | Title | 0:16 | S1 | — |
| 2 | Problem and motivation | 0:48 | S1 | — |
| 3 | Dataset | 0:52 | S1 | funnel of four numbers |
| 4 | Class balance of the sample | 0:35 | S1 | bar chart of the per-product caps |
| 5 | Methods and algorithms | 0:50 | S2 | pipeline diagram (shapes and arrows) |
| 6 | Test F1 per product for four models | 0:32 | S2 | table |
| 7 | Results: routing vs. baseline | 0:47 | S2 | `slide_routing_vs_baseline.png` |
| 8 | Where the model makes mistakes | 0:39 | S2 | `linear_svm_confusion_matrix.png` |
| 9 | Clusters follow issues, not just products | 0:44 | S2 | `tsne_four_panels.png` |
| 10 | Why sparse beats compressed (SVD) | 0:38 | S3 | `svd_components_vs_macro_f1.png` |
| 11 | Monetary relief | 0:47 | S3 | `slide_relief_lift.png` |
| 12 | What the model learned and when to trust it | 0:47 | S3 | `error_confidence_distribution.png` |
| 13 | Demo | 0:23 | S3 | `demo_screenshot.jpg` |
| 14 | Worked example: one complaint, start to finish | 0:48 | S3 | shapes built on the slide |
| 15 | Conclusion and future directions | 0:54 | S1 | — |
| 16 | Questions / thank you | — | all | — |

### 1. Title (S1)
**On the slide:** DSCI-CSC 4850 Machine Learning · Griev.AI.ance: Routing Consumer Financial
Complaints with Machine Learning · Raina Bethea, Omar Elkady, Victor Googe.

**Say:** Introduce the team in one sentence and the one-line idea: we read a complaint's text and
predict where it should go.

### 2. Problem and motivation (S1)
**On the slide:**
- The CFPB receives millions of complaints: 2.36M with a narrative from Aug 2023 to Jul 2026
- Each one must reach the team for its product (11 products)
- About 6% end in monetary relief, the costliest outcome
- Task 1: narrative → product (11 classes) · Task 2: narrative → will it get monetary relief?

**Say:** Why misrouting matters (slower resolution, wasted analyst time). We use the text the
consumer wrote, not the form fields. Macro-F1 is our main metric because the classes are
imbalanced and we care about small products too.

### 3. Dataset (S1)
**On the slide:**
- CFPB Consumer Complaint Database, Aug 2023 – Jul 2026 (one product taxonomy)
- CFPB stopped publishing narratives Aug 14, 2026 → we rebuilt from the Internet Archive copy
- 17.1M rows → 2.36M narratives → 1.18M unique → 162,500 sampled (130,000 train / 32,500 test)
- Template letters: one appears 29,024 times

**Say:** The surprise was duplicates. Almost half the narratives are copy-paste template letters,
so we deduplicated on cleaned text and dropped texts filed under more than one product.
Placeholders like XXXX were removed and dollar amounts replaced with one token.

### 4. Class balance of the sample (S1)
**On the slide:** bar chart of the per-product caps, 35,000 (credit reporting) down to 5,000
(prepaid card, debt/credit management).

**Say:** Credit reporting is 53% of the unique narratives and debt or credit management under half
a percent (119:1), so a model would mostly learn credit reporting. Capping brings it to 7:1 and
keeps the real order of product sizes. The cost is a test set that's more balanced than real
traffic.

### 5. Methods and algorithms (S2)
**On the slide (a simple diagram):**
- Text → TF-IDF (words + bigrams, 100k features, fit on train only)
- Sparse models: Naive Bayes, Complement NB, Logistic Regression, Linear SVM
- Truncated SVD → 300 dense features → k-NN, Random Forest, Gradient Boosting, MLP
- Tuning: 3-fold stratified cross-validation on the training set; test set used once

**Say:** Why two feature types: trees, neighbors and neural nets are slow on 100,000 sparse
dimensions, so they get the SVD (LSA) version. Every model uses the same split and the same
tuning protocol, so the comparison is fair. The relief task uses class-weighted logistic regression
with PR-AUC, because only 5.6% are positive.

### 6. Test F1 per product (S2)
**On the slide:** F1 for Naive Bayes, MLP, logistic regression and linear SVM on each of the 11
products (report Table III).

**Say:** Across a row, scores rise from naive Bayes to the SVM for almost every product; the SVM is
best or tied everywhere except prepaid cards. Down a column, mortgages and student loans stay above
0.87 for every model, while debt or credit management stays near 0.5 whichever model we use, so the
difficulty there is in the data. (This slide comes before the overall result, so a short lead-in
helps: "here's the per-product view; the overall numbers come next".)

### 7. Results: routing vs. baseline (S2)
**Figure:** `slide_routing_vs_baseline.png`

**On the slide:** Best: **Linear SVM, macro-F1 0.784, accuracy 80.6%** · Mid-term baseline: 0.695.

**Say:** The gray bar is our mid-term naive Bayes baseline (5,000 unigrams). Better features and
tuning alone bring naive Bayes to 0.723; the linear SVM reaches 0.784, a gain of 0.089. The blue
bars (sparse features) beat every orange bar (SVD features), including the MLP at 0.747.
Cross-validation (0.777) matches the test score, so we didn't overfit the tuning.

### 8. Where the model makes mistakes (S2)
**Figure:** `linear_svm_confusion_matrix.png`

**On the slide:**
- Easiest: student loans (F1 0.92), mortgages (0.92), with distinctive words and servicer names
- Hardest: debt/credit management (0.50), payday loans (0.69)
- Main mix-ups: debt collection ↔ credit reporting, money transfer ↔ checking

**Say:** Many errors are real ambiguity. A debt-collection complaint is often about a collection
account on a credit report, and consumers choose the product themselves.

### 9. Clusters follow issues, not just products (S2)
**Figure:** `tsne_four_panels.png` (student loan, mortgage, credit reporting and debt collection
panels cropped from `tsne_2d_scatter.png` by `make_slide_figures.py`)

**On the slide:** 0.19 agreement between k-means clusters (k = 25) and product labels (adjusted Rand
index) · 33% of gift-card complaints get relief vs under 1% for credit reporting · clusters also
catch template campaigns, like a January 2025 Cash App letter.

**Say:** Without labels, student loans and mortgages still form their own islands, while credit
reporting and debt collection share a region, the pair the classifier confuses. K-means only
partly matches products because many clusters group complaints by issue or template campaign. The
themes also track relief.

### 10. Why sparse beats compressed (S3)
**Figure:** `svd_components_vs_macro_f1.png`

**On the slide:** 100 components keep 88% of full-TF-IDF macro-F1 · 300 keep 94% · 500 keep 96%.

**Say:** This answers why the nonlinear models lost: compressing to 300 dimensions already costs a
linear model about 0.05 macro-F1, and the nonlinear models don't win it back. The rare words that
SVD throws away (company names, specific terms) are exactly what helps classify.

### 11. Monetary relief (S3)
**Figure:** `slide_relief_lift.png`

**On the slide:** Best: text + product + company, **PR-AUC 0.393 = 7× the 5.6% base rate**,
ROC-AUC 0.915 · Catches 59% of relief cases while flagging 10% of complaints.

**Say:** Accuracy is useless here (always saying "no" is 94% accurate), so we use PR-AUC, where
random is 0.056. The text does most of the work. Company adds the most on top, because company
policy matters: the credit bureaus almost never pay, American Express pays in about 35% of cases.

### 12. What the model learned and when to trust it (S3)
**Figure:** `error_confidence_distribution.png`

**On the slide:**
- Top features are often company names (Equifax, MOHELA, Zelle, Capital One)
- Confidence > 0.9: 46% of complaints, 94.9% accurate
- Send confidence ≤ 0.7 to a human: 29% of complaints, catches about 65% of errors
- Leakage check: removing near-duplicate templates changes macro-F1 only 0.776 → 0.771

**Say:** Wrong predictions are usually low-confidence, so the system can route the easy ones and
pass the uncertain ones to a person.

### 13. Demo (S3)
**Figure:** `demo_screenshot.jpg` (Streamlit app, run locally). Use the screenshot, not a live
demo; a live demo adds risk and time.

**Say:** You paste a complaint and get the top-3 products, a relief score and the words that drove
the prediction. It uses logistic regression because that model gives probabilities.

### 14. Worked example (S3)
**On the slide:** the app's Zelle-scam sample complaint and what the saved models return:
- Cleaning: `{$1,500.00}` → `dollaramount`
- Routed to Money Transfer 96%, Checking/Savings 3%, Credit Card 0.2%
- Words that pushed it: zelle, money, bank, scam, send dollaramount
- Relief score 49%, under the 73% flag, so marked Unlikely

**Say:** Walk through the steps in order: clean, TF-IDF, route, explain, relief. Checking/Savings
coming second is the same pair as on slide 8, and the relief score is a ranking, not a probability,
because of class weighting.

### 15. Conclusion and future directions (S1)
**On the slide:**
- Linear SVM on TF-IDF: 0.784 macro-F1 (baseline 0.695); relief ranked at 7× the base rate
- Confidence scores can send uncertain complaints to people
- Limits: balanced sample, random split, leans on company names
- Future: fine-tune DistilBERT/BERT or a reinforcement learning classification model (JEV) and
  compare with few-shot LLMs · test on a time-based split (drift, new template campaigns) ·
  predict sub-product and issue (hierarchical) · mask company names to test robustness ·
  calibrated confidence for human review

**Say:** Limitations in one breath: the sample is more balanced than real traffic, we used a random
split rather than a time-based one, and the model leans on company names. Each future direction
addresses one of these. Whoever presents this slide should be ready to explain the JEV item.

### 16. Questions / thank you
There are no backup slides. For detailed questions (MLP training curve, per-model settings), use
the report's figures and tables.

## Rehearsal plan

1. **Tonight (Nov 29):** two full run-throughs with a timer (target 9:30–10:30). Practice the
   handoffs ("Now Victor will show our results"). If you run long, move slide 6 (F1 per product)
   after the Questions slide as a backup; that saves about 35 seconds.
2. **Before class Nov 30:** export to PDF as a backup, submit the slides (one upload for the team),
   and bring the file on a USB drive.

## Q&A bank (likely questions, short answers)

- **Why macro-F1 and not accuracy?** Classes are imbalanced; macro-F1 weights all 11 products
  equally, so small products like prepaid cards count as much as credit reporting.
- **Why did the linear SVM beat the neural network?** The MLP only saw 300 SVD features, which
  already lose about 0.05 macro-F1 for a linear model. Text has many sparse, informative features,
  which suits linear models (Joachims, 1998).
- **Did you try BERT/transformers?** It was our stretch goal; it needs a GPU. It's our first
  future direction.
- **How do you know you didn't overfit?** Hyperparameters were chosen by 3-fold CV on the training
  set only; the test set was used once. CV macro-F1 (0.777) matches test (0.784).
- **What about duplicate template letters leaking into the test set?** Exact duplicates were
  removed. 5.6% of test complaints share their first 200 characters with a training complaint;
  removing them changes macro-F1 only from 0.776 to 0.771.
- **Is the test set realistic?** It's capped per product, so it's more balanced than real traffic
  (53% credit reporting). Accuracy on real traffic would differ; we say this in the report.
- **Why is debt/credit management so hard?** Smallest class (5,000), and its complaints read like
  debt-collection or credit-report complaints: 19% are predicted as debt collection.
- **Isn't relying on company names cheating?** The company is in the text and is a real clue (e.g.,
  MOHELA only services student loans). The risk is new companies; testing with names masked is
  future work.
- **How does your relief result compare with Wang et al.?** They report ROC-AUC 0.78 on a
  time-based split; ours is 0.915 on a random split of a different sample, so the numbers are not
  directly comparable.
- **Why truncated SVD instead of PCA?** TF-IDF is a huge sparse matrix; truncated SVD works
  directly on it without centering (which would make it dense). On text it's called LSA.
- **What did k-means find?** Themes, not just products: issue clusters (unauthorized
  transactions, merchant disputes), template campaigns (Cash App, Zelle), even a Wells Fargo
  cluster. ARI 0.19 against products. Relief rates differ a lot by theme (gift cards 33%).
- **Is the worked example a real complaint?** It's one of the app's built-in sample complaints. It
  isn't in our dataset, so the model never saw it during training or testing.
- **Why is a 49% relief score "unlikely"?** Class weighting inflates the scores; the cutoff (0.73)
  maximized F1 on out-of-fold training predictions. Read the score as a ranking.
- **Can we try the demo?** It runs locally (`python -m streamlit run app/streamlit_app.py` after
  the notebooks save the models); it isn't hosted online.
- **How would this be used in practice?** Auto-route high-confidence complaints (>0.9 is 95%
  accurate) and send low-confidence ones (≤0.7) to a person.
- **Where did the data come from if the CFPB removed narratives?** The official CFPB bulk file as
  archived by the Internet Archive on Aug 15, 2026, the day after the removal.
