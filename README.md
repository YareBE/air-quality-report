# reports

Written coursework reports. Currently one.

---

## Comparing five supervised learning models on air quality classification

**[air-quality-classification-comparison.pdf](air-quality-classification-comparison.pdf)** —
34 pages, NeurIPS format, **written in Spanish**.

*Comparativa de cinco modelos de Aprendizaje Automático Supervisado aplicados a la
clasificación de la calidad del aire.*

### The study

Air quality is conventionally reported through the US EPA's Air Quality Index, which maps
individual pollutant concentrations onto fixed thresholds and takes the worst one. That
approach cannot capture interactions between variables, and it ignores context that is cheap
to measure — temperature, humidity, population density, distance to industrial areas — but
not part of the formula. The question this report asks is whether supervised models fed
those contextual variables can classify air quality well enough to stand in for parts of the
sensor array, which matters because monitoring stations are expensive enough that inhabited
areas routinely go unmonitored.

Five models are compared on a four-class problem (Good, Moderate, Poor, Hazardous) over nine
continuous predictors: artificial neural networks, support vector machines, k-nearest
neighbours, decision trees, and **DoME**, a deterministic symbolic regression algorithm
(Rivero et al., 2022). Each is tuned by grid search under 5-fold cross-validation and scored
with macro and weighted F1, per-class precision and recall, and confusion matrices, chosen
over accuracy because the target is deliberately imbalanced.

**Dataset.** *Air Quality and Pollution Assessments* (Mujtaba Mateen, Kaggle, Apache 2.0):
5000 instances, no missing or duplicate values, class distribution 40 / 30 / 20 / 10 %.

### Headline result

| model | best configuration | macro F1 | s.d. | recall on *Hazardous* |
|---|---|---:|---:|---:|
| SVM | RBF, C = 10.0, γ = 1.0 | 0.9470 | 0.0089 | 0.794 |
| ANN | topology [50, 25] | 0.9438 | 0.0089 | 0.796 |
| DoME | maximumNodes = 180 | 0.9401 | 0.0072 | 0.710 |
| k-NN | k = 15 | 0.9278 | 0.0110 | 0.645 |
| Decision tree | max_depth = 10 | 0.9263 | 0.0105 | 0.753 |

Every model clears 0.92 macro F1, so the ranking at the top is less interesting than it
looks — and the report says so rather than declaring a winner. A Wilcoxon signed-rank test
over the five folds cannot reject the null hypothesis that SVM and ANN perform equally.
The reasoning behind that is the sharpest methodological point in the paper: with N = 5, the
*smallest attainable* p-value is 0.0625 if one model wins all five folds and 0.1250 if it
wins four. Five-fold cross-validation therefore cannot produce a significant result at
α = 0.05 no matter how the folds come out, so the difference between 0.947 and 0.944 was
never going to be decidable by this test. SVM is recommended on operational grounds, not
statistical ones.

The finding with the most practical weight is DoME's. At 0.9401 it is within striking
distance of the top two, and because it emits an explicit algebraic expression rather than a
weight matrix, its prediction logic can be embedded directly in a low-cost sensor
microcontroller with no runtime numerical library — which is exactly the deployment scenario
the introduction argues for.

The consistent weakness is the minority class. Recall on *Hazardous* never exceeds 0.80 for
any model, and misclassifying dangerous air as merely poor is the asymmetric error that
matters: it suppresses a health alert, where the reverse error only raises a spurious one.
Between 20 % (ANN) and 36 % (k-NN) of genuinely hazardous instances are classified as *Poor*.
No model ever confuses *Good* with *Hazardous* — the difficulty is entirely at the boundaries
between adjacent classes.

### The literature review

This is the part of the report worth reading. Rather than summarising prior work, it audits
it, and several published results do not survive:

- **Amado & Dela Cruz (2018)** report 99.56 % ANN accuracy on a similar task. The report
  notes they apply no balancing technique and use accuracy as the sole quality indicator on
  what is almost certainly an imbalanced problem — and, separately, that they train on 750
  instances with an unstratified 70/30 split and **exclude the Hazardous class entirely**,
  which is the class every model in this study finds hardest.
- **Vishwakarma et al. (2025)** report an SVM whose metrics were measured **only on the
  training set**, making the reported figures a direct measure of overfitting.
- **Jirapattarasakul et al. (2025)** correctly identify that imbalance demands robust
  metrics, then discuss their results almost entirely in terms of global accuracy anyway.

The review also produces a concrete contradiction rather than agreement. Amado & Dela Cruz
justify a polynomial kernel on the grounds that it performs better with several predictors;
here the degree-3 polynomial kernel was by a wide margin the *worst* configuration tested
(F1 = 0.5242 at C = 1.0), and the report attributes the discrepancy to differences in
preprocessing rather than waving it away.

### Stated limitations

Both are documented in the report itself, not discovered afterwards:

1. **Global Min-Max normalisation applied before cross-validation.** The scaling parameters
   are computed over the whole filtered dataset rather than per training fold, which admits a
   small amount of information transfer from test to train. The report identifies this as
   data leakage in the same terms it uses to criticise other papers, and argues it is an
   acceptable design compromise given the sample size — but it is a real methodological
   inconsistency and is presented as one.
2. **The dataset is at least partly synthetic.** It is documented as web-scraped and merged
   from WHO and World Bank sources, but it contains physically impossible values: relative
   humidity up to 128.1 %, ambient temperatures up to 58.6 °C, and negative concentrations of
   SO₂ (−6.2 ppb) and PM10 (−0.2 µg/m³). This bounds how far the results transfer to real
   deployment, and the report says so explicitly rather than quietly filtering the rows.

Proposed future work: SMOTE and its boundary-focused variants for the imbalance; feature
selection, given a Pearson correlation of 0.973 between PM2.5 and PM10; and ensemble methods
(Random Forest, XGBoost), which the literature review identifies as the field's actual state
of the art and which this comparison does not include.

### Why there is no code here

The Julia implementation is built on scaffolding supplied with the course and is not the
authors' own work, so publishing it would misrepresent what was written. The report is the
deliverable.

### Attribution

Coursework for the second year of the AI degree at the Universidade da Coruña, written by a
group of four: **Yare Brea Espinosa**, **Raúl Cayón Fernández**, **Pablo Fernández Ríos** and
**Paula Rodil Lamas**. The report itself is unmodified and in Spanish; this summary is not a
translation of it.

Licensed under the MIT License — see [LICENSE](LICENSE).
