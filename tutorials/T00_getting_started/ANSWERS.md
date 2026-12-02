# T00 · Answers

**Name:NUR IMAN BIN MAHAZIR
**Student ID:QIU-202410-007799
**Course code:BME4123

## Question 1 · Environment check

```python src/environment_check.py
Python 3.14.10  (C:\Users\User\BME4123\BCS2044_BCS2143_BME4123_AI_1126\.venv\Scripts\python.exe)
Matplotlib is building the font cache; this may take a moment.
  numpy       2.5.5
  matplotlib  3.11.2
  seaborn     0.13.2
  sklearn     installed
  dotenv      installed

AI laboratory environment is ready.
(.venv) PS C:\Users\User\BME4123\BCS2044_BCS2143_BME4123_AI_1126>
```

## Question 2 · Check results

```
('A', 'Dirty') -> Suck
('A', 'Clean') -> Right
('B', 'Dirty') -> Suck
('B', 'Clean') -> Left
```

## Question 3 · Explain it

1. Why is this a simple reflex agent and not a model-based agent?

   A simple reflex agent chooses its action based only on the current percept. It checks its current location and the status of the square. It does not remember previous actions or store information about the other square. Therefore, it is a simple reflex agent rather than a model-based agent.

2. A situation where the agent behaves badly, and the extra information that would fix it:

   The agent may behave badly if it keeps moving between square A and square B without remembering which squares have already been cleaned. It may continue moving even when both squares are clean. This problem could be fixed by giving the agent memory of the previous square's status and information about which squares have already been cleaned.

---

## AI use declaration

Tick one and describe briefly. Be honest: using AI is allowed, hiding it is not.

- [ ] I did not use any AI tool for this tutorial.
- [x] I used GitHub Copilot or another AI tool, as described below.

| Question | Tool | What I asked or accepted | What I changed or checked myself |
|Q2 and Q3|ChatGPT|Asked for help completing the vacuum agent function and explaining its behaviour.|Checked the function against the tutorial instructions and ran the provided checker.|
| | | | |
