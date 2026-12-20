# Suitable University Major: a CLIPS expert system

A small expert system that recommends an academic field from a student's interests and aptitudes. The rules live in CLIPS, the interface is Python and Tkinter.

Team project for a knowledge based systems course, built by Abdelrahman Ahmed Yassin, Abdelrahman Nageh Aboelgoud, Amr Ahmed Elbashtly and Mazen Mohamed Mehrez.

## How it works

1. The GUI asks eight questions, each answered on a 1 to 5 scale: math aptitude, programming interest, security interest, AI interest, preference for practical work, networking interest, web and mobile interest, data interest.
2. The answers become one fact on the `student` template in CLIPS.
3. Nine rules score four fields, each with a confidence value: Computer Science, Information Technology, Artificial Intelligence, Cyber Security.
4. The result screen shows the recommended field with its description, match score, suggested courses and career paths.

## Files

```
Suitable University Major Project/
  task.py             # Tkinter GUI, question flow, loads the CLIPS knowledge base
  knowledge_base.clp  # deftemplates (student, recommendation) and 9 rules
```

## Run

```bash
pip install clipspy
python "Suitable University Major Project/task.py"
```

The GUI loads `knowledge_base.clp` from a hardcoded path (`E:/Expert system task/knowledge_base.clp` at line 42 of `task.py`), so change that line to the folder you cloned the repo into before running.

## Knowledge base shape

```
(deftemplate student
  (slot math-aptitude (type INTEGER) (default 0))
  (slot programming-interest ...)
  ...)

(deftemplate recommendation
  (slot field (type STRING))
  (slot score (type INTEGER))
  (slot confidence (type FLOAT)))
```

Each rule matches on thresholds in the student fact and asserts a recommendation, for example: math aptitude at least 4, programming interest at least 4 and data interest at least 3 recommends Computer Science with 0.9 confidence. A moderate variant of the same rule covers weaker signals, so the system can still answer when nothing is strong.

## Next steps

- Load the knowledge base relative to the script (`os.path.dirname(__file__)`) instead of a fixed Windows path.
- Save and compare past answers, so the recommendation shows what would change the outcome.
- Move the questions and field descriptions into a data file instead of `task.py`.
