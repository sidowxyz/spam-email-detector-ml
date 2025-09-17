# Spam Email Detector (Machine Learning)

A minimal command‑line spam email detector built with scikit‑learn. It loads a pre‑trained vectorizer and model from pickle files and predicts whether a given email text is spam or not.

## Requirements

- Python 3.7–3.10
- scikit-learn == 0.22.1

Install:

```bash
pip install scikit-learn==0.22.1
```

## Project Structure

- `spam.py` — CLI script to load the vectorizer/model and run a prediction
- `count_vactor_email.pickle` — trained CountVectorizer (required at runtime)
- `spam_email_detactor.pickle` — trained classifier (required at runtime)

## Quick Start

1) Ensure the required pickle files are present in the same directory as `spam.py`:
   - `count_vactor_email.pickle`
   - `spam_email_detactor.pickle`

2) Run the script:

```bash
python spam.py
```

3) When prompted, paste/type the email text. You will see a prediction like:
- "It's spam Mail. Be careful." or
- "It's not spam Mail :)"

## Notes

- The pickled vectorizer and model were trained offline and are required for predictions. If you change scikit‑learn versions, re‑training/re‑exporting may be needed to maintain compatibility.
- Filenames intentionally match those referenced in `spam.py`. If you rename them, update the paths in that file accordingly.

## License

This project is licensed under the terms of the LICENSE file in this repository.
