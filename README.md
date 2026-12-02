# Social Media and Mental Health Risk Prediction

Analysis of 481 survey responses examining whether social media behaviour predicts self-reported mental health burden, with a classifier for identifying likely counselling need.

INFO 5810, University of North Texas.

## Dataset

481 survey responses across 21 questions covering demographics, platform use, daily screen time, and twelve 1-to-5 scale items on distraction, worry, concentration, social comparison, validation seeking, depression, interest fluctuation and sleep.

## Feature engineering

Four composite scores were built from the scale items:

| Score | Built from |
| --- | --- |
| ADHD | Easily distracted, concentration difficulty, restlessness without social media |
| Anxiety | Bothered by worries, restlessness, sleep issues |
| Self-esteem | Reverse-scored comparison frequency, comparison feelings, validation seeking |
| Depression | Depression frequency, interest fluctuation, sleep issues |

These combine into a single mental health score. Respondents scoring 12 or above are labelled as likely needing counselling: **263 of 481, or 54.7%**. That is the baseline any model has to beat.

## Findings

### Counselling need rises steadily with screen time

| Daily social media use | Respondents | Flagged as needing counselling |
| --- | --- | --- |
| Less than 1 hour | 34 | 11.8% |
| 1 to 2 hours | 70 | 25.7% |
| 2 to 3 hours | 101 | 50.5% |
| 3 to 4 hours | 93 | 65.6% |
| 4 to 5 hours | 67 | 64.2% |
| More than 5 hours | 116 | 74.1% |

This is the central result. The rate climbs from 11.8% to 74.1% across the usage bands, rising at every step but one. Daily usage correlates 0.421 with the mental health score.

### What correlates most strongly with mental health burden

| Item | Correlation |
| --- | --- |
| Difficulty concentrating | +0.752 |
| Frequency of feeling depressed | +0.701 |
| Easily distracted | +0.684 |
| Bothered by worries | +0.683 |
| Restlessness without social media | +0.676 |
| Sleep issues | +0.622 |
| Social comparison frequency | +0.590 |
| Daily usage time | +0.421 |
| Age | -0.274 |

Age is the only negative: older respondents report lower burden.

### Three behavioural segments

K-Means over daily usage and mental health score:

| Segment | Share | Avg daily use | Avg mental health score |
| --- | --- | --- | --- |
| Low use, low burden | 33.9% | 2.05 hrs | 8.81 |
| Heavy use, high burden | 36.4% | 5.15 hrs | 13.57 |
| Moderate use, high burden | 29.7% | 2.83 hrs | 13.97 |

The third segment is the interesting one. Nearly a third of respondents report high burden on moderate usage, so screen time alone does not separate the groups.

## Models

Two feature sets were tested, and the difference between them is the point.

**Behaviour and demographics only** (age, gender, relationship status, daily usage, purposeless use, distraction frequency, comparison frequency, validation seeking):

| Model | Accuracy | ROC-AUC |
| --- | --- | --- |
| Logistic Regression | 84.5% | 0.904 |
| SVM | 84.5% | 0.910 |
| Random Forest | 80.4% | 0.861 |

Against a 54.7% baseline, that is roughly 30 points of genuine lift from behavioural signals alone. Most important features: comparison frequency, age, distraction frequency, daily usage time.

**Including the composite scores as features:**

| Model | Accuracy | ROC-AUC |
| --- | --- | --- |
| Logistic Regression | 91.8% | 0.973 |
| SVM | 89.7% | 0.961 |
| Random Forest | 88.7% | 0.960 |

**Treat the second table with caution.** The target is derived arithmetically from the anxiety, depression and self-esteem scores, so feeding those same scores back in as features partly reconstructs the label rather than predicting it. The higher accuracy is largely leakage. The behaviour-only model is the honest answer to the actual question.

## Limitations

1. **Association, not causation.** The data cannot establish that social media use causes poorer mental health. Both directions are plausible.
2. **The label is constructed, not clinical.** It is a threshold on a composite of self-reported items, not a diagnosis.
3. **Self-selected sample of 481.** Not population-representative.
4. **Self-reported screen time** is known to be unreliable.

## Files

| File | Contents |
| --- | --- |
| `social_media_analysis_latest.ipynb` | Analysis notebook |
| `smmh.csv` | Survey dataset, 481 responses |
| `Final_Project_Report_Social_Media_Mental_Health.docx` | Written report |
| `SocialMedia_MentalHealth_Finalppt (1).pptx` | Presentation |

## Reproduce

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook social_media_analysis_latest.ipynb
```

## Tech

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Tableau.
