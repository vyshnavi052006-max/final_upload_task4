# Task 2: Responsible AI and Model Interpretation

This task analyzes model explainability, subgroup performance, possible bias,
and mitigation steps for a supervised classification model.

## Files

- `responsible_ai_model_interpretation.ipynb` - notebook with model training,
  feature importance, SHAP explanations, subgroup checks, and plots.
- `bias_mitigation_writeup.md` - short write-up summarizing interpretation,
  bias checks, and mitigation recommendations.
- `requirements.txt` - dependencies needed to run the notebook.

## Exact Commands

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook responsible_ai_model_interpretation.ipynb
```

Run all cells in the notebook from top to bottom.

## Notes

The scikit-learn breast cancer dataset does not include demographic sensitive
attributes such as gender, race, age, or income. Because of this, the notebook
does not claim demographic fairness. Instead, it checks performance across
clinically relevant feature-based subgroups such as small vs. large tumor radius.
