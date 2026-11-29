# LearnPath in Google Colab

Mary Balemba | ITAI2376 | Option 4

This is the Python version of LearnPath. It uses lesson documents, a bounded expression checker, SQLite learner memory and a contextual bandit for explanation selection.

Open the notebook in Google Colab and run the cells in order. A CPU runtime is sufficient. Start with optional Gemini rewriting off. Use a nickname and download a checkpoint before ending the session.

For a local run:

```bash
python -m pip install -r requirements.txt
python evaluate.py
python -m unittest discover -s tests -v
```

[Try the browser version](https://marybalemba618.github.io/ITAI2376-Deep-Learning-Portfolio/)

The website saves progress in the browser. This notebook uses SQLite. Their progress records are separate. Optional rewriting changes lesson wording and does not grade answers. Configure optional keys through Colab Secrets.
