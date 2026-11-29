# LearnPath final project

Mary Balemba | ITAI2376

Option 4: Interactive Learning Companion  
Development environment: Google Colab

[Open LearnPath](https://marybalemba618.github.io/ITAI2376-Deep-Learning-Portfolio/)

LearnPath is my beginner Python practice website. It gives short lessons, checks expressions and offers hints after a mistake. A contextual bandit chooses explanation styles from feedback. A separate practice estimate adjusts the difficulty.

## Project files

- [Source code and setup](source/README.md)
- [Colab notebook](submissions/FN_Notebook_MaryBalemba_LearnPath_ITAI2376.ipynb)
- [Proposal](submissions/FN_Proposal_MaryBalemba_LearnPath_ITAI2376.pdf)
- [Final report](submissions/FN_Report_MaryBalemba_LearnPath_ITAI2376.pdf)
- [User guide](submissions/FN_Guide_MaryBalemba_LearnPath_ITAI2376.pdf)
- [Code package](submissions/FN_Code_MaryBalemba_LearnPath_ITAI2376.zip)

## What I learned

Building LearnPath helped me connect lessons, feedback and saved practice in one application. I learned to check invalid inputs and repeated answers as carefully as correct answers. The software tests cover the tutor's behavior. A student study would help me evaluate how well the explanations support learning.

## Run locally

```bash
cd source/website
python -m http.server 8000 --directory dist
```

Open http://localhost:8000. Run `node --test tests/*.test.js` from the website folder to check the browser engine.

For Colab, upload the notebook to https://colab.research.google.com and run the cells in order. The website works independently of Colab and needs no API key.
