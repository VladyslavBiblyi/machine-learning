# Network event preprocessing

[Notebook](data_prep_analysis.ipynb) · [Run in Colab](https://colab.research.google.com/github/VladyslavBiblyi/machine-learning/blob/main/network-event-preprocessing/data_prep_analysis.ipynb) · [All projects](../)

The [CSV](cybersecurity_intrusion_data.csv) contains **9,537 sessions**. The encryption field includes 1,966 literal `None` values. Reading the file with default missing-value rules can silently erase this category. The loader preserves it and handles empty cells separately.

After removing session IDs and separating the label, the pipeline learns transformations from 7,629 training rows. It produces the same 17 feature columns for 1,908 held-out rows. Assertions check that the category survived encoding and all values are finite.

Among numeric training features, failed logins had the strongest observed correlation with the label (0.368), followed by login attempts (0.288). This notebook covers preprocessing and descriptive statistics only.
