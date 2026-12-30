# capstone_1

TicketSense: an LLM order desk for Kartly (Capstone 1). The graded notebook is `TicketSense_Assignment.ipynb`.

## How this notebook was run

- It was run locally in Jupyter (not on Colab). I added a small cell that loads the Groq key(s) from a local `.env` file. The `.env` file is not in this repo and no key is printed anywhere.
- Because of the free-plan daily token limit, the notebook can move to a second Groq key when a model's daily limit is reached (I used up to 4 keys of my own).
- Every model answer is cached on disk, so the final run mostly reused saved answers. That is why `budget_report()` shows few live calls: 0 tokens for gpt-oss-20b and 20,758 tokens (17 live calls) for gpt-oss-120b in the last run.
- An earlier run got 4/5 on Task 12 because the 120b daily limit had been reached. After the limit reset, the final run passed 5/5.
