# SMS Spam Collection

The bundled `sms_spam_collection.csv` is the local backup from the supplied project. It contains **5,574 messages**, with **4,827 ham** and **747 spam** labels. Columns are `label_name`, `text`, and numeric `label` (`ham=0`, `spam=1`).

Source: [UCI Machine Learning Repository — SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection).

Citation: Almeida, T. & Hidalgo, J. (2011). *SMS Spam Collection* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C5CC84>.

License: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The CSV is a reformatted copy with column headers and a numeric label added by the original project. Message text belongs to the source corpus; it is not personal correspondence contributed by this repository's authors.

The notebook keeps repeated messages and uses a row-level split. See the [evaluation caveat](../docs/REPRODUCIBILITY.md#duplicate-message-caveat). The exact CSV SHA-256 is recorded in [results/summary.json](../results/summary.json).
