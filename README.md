# python
Checklist of topics and notes of python for devops

# Python for DevOps: Final Checklist

Tick each box as you finish. **Rule for every topic:** watch the video, read the matching doc section, then write your own small script. Don't move on until it runs.

> **About video links:** The CS50P link is a direct, verified video. The others are YouTube search links that land on the right topic (pick a recent, well-rated video under 1 hour). Reliable channels: Corey Schafer, mCoding, ArjanCodes, freeCodeCamp.

**Total time:** about 10-14 weeks alongside college. Do Stage 1 before anything else.

---

## Stage 1: Python fundamentals (4-6 weeks)

CS50P covers all of this in order. Do every problem set.

- Full video (~16 hrs): https://www.youtube.com/watch?v=nLRL_NcnK-4
- Course site, notes, and problem sets: https://cs50.harvard.edu/python/2022/

- [ ] Lecture 0: Functions, variables, data types
- [ ] Lecture 1: Conditionals
- [ ] Lecture 2: Loops
- [ ] Lecture 3: Exceptions
- [ ] Lecture 4: Libraries and modules (`random`, `sys`, writing your own modules)
- [ ] Lecture 5: Unit tests
- [ ] Lecture 6: File I/O
- [ ] Lecture 7: Regular expressions
- [ ] Lecture 8: Object-oriented programming
- [ ] Problem sets for all lectures completed

---

## Stage 2: Intermediate Python (about 1 week)

- [ ] **2.1** List, dict, and set comprehensions; `lambda`; `*args` and `**kwargs`
  - Video: https://www.youtube.com/results?search_query=corey+schafer+python+list+comprehensions
- [ ] **2.2** Iterators and generators (`yield`)
  - Video: https://www.youtube.com/results?search_query=corey+schafer+python+generators
- [ ] **2.3** Decorators
  - Video: https://www.youtube.com/results?search_query=corey+schafer+python+decorators
- [ ] **2.4** Context managers (`with` statement)
  - Video: https://www.youtube.com/results?search_query=corey+schafer+python+context+managers
- [ ] **2.5** Type hints (basic only)
  - Video: https://www.youtube.com/results?search_query=python+type+hints+tutorial+arjancodes

---

## Stage 3: Environments and tooling (2-3 days)

- [ ] **3.1** `venv`, `pip`, `requirements.txt`, project structure
  - Video: https://www.youtube.com/results?search_query=corey+schafer+python+venv
  - Docs: https://docs.python.org/3/library/venv.html
- [ ] **3.2** `pyproject.toml` basics, `uv` (optional, modern tool)
  - Video: https://www.youtube.com/results?search_query=uv+python+package+manager+tutorial
  - Docs: https://docs.astral.sh/uv/
- [ ] **3.3** Code formatting and linting with `ruff` or `black`
  - Video: https://www.youtube.com/results?search_query=ruff+python+linter+formatter+tutorial
  - Docs: https://docs.astral.sh/ruff/

---

## Stage 4: Python for automation (4-5 weeks)

Study in this order and build something small with each topic.

- [ ] **4.1** `os`, `pathlib`, `shutil`, `glob`: files, folders, paths, copying, moving, environment variables (`os.environ`)
  - Video (os): https://www.youtube.com/results?search_query=corey+schafer+python+os+module
  - Video (pathlib): https://www.youtube.com/results?search_query=python+pathlib+tutorial
  - Docs: https://docs.python.org/3/library/pathlib.html
- [ ] **4.2** `subprocess`: running shell commands from Python
  - Video: https://www.youtube.com/results?search_query=corey+schafer+python+subprocess
  - Docs: https://docs.python.org/3/library/subprocess.html
- [ ] **4.3** `argparse` and `click`: building command-line tools
  - Video (argparse): https://www.youtube.com/results?search_query=python+argparse+tutorial
  - Video (click): https://www.youtube.com/results?search_query=python+click+tutorial
  - Docs: https://docs.python.org/3/howto/argparse.html
- [ ] **4.4** `json`, `csv`, and YAML (`PyYAML`): reading and writing config and data files
  - Video (json): https://www.youtube.com/results?search_query=corey+schafer+python+json
  - Video (yaml): https://www.youtube.com/results?search_query=python+yaml+pyyaml+tutorial
  - Docs: https://docs.python.org/3/library/json.html
- [ ] **4.5** `datetime` and `time`: timestamps, log times, time differences
  - Video: https://www.youtube.com/results?search_query=corey+schafer+python+datetime
  - Docs: https://docs.python.org/3/library/datetime.html
- [ ] **4.6** `requests`: calling REST APIs, headers, authentication, status codes, handling errors and retries
  - Video: https://www.youtube.com/results?search_query=corey+schafer+python+requests+module
  - Docs: https://requests.readthedocs.io
- [ ] **4.7** `logging`: levels, handlers, formats, logging to files
  - Video: https://www.youtube.com/results?search_query=corey+schafer+python+logging+basics
  - Docs: https://docs.python.org/3/howto/logging.html
- [ ] **4.8** Secrets and config: `python-dotenv`, never hardcoding passwords or API keys
  - Video: https://www.youtube.com/results?search_query=python+dotenv+tutorial
  - Docs: https://pypi.org/project/python-dotenv/

### Mini-projects for Stage 4
- [ ] Backup/cleanup script (4.1, 4.5, 4.7)
- [ ] Log parser that summarizes errors (4.1, regex from CS50P, 4.4)
- [ ] Website health checker with alerts (4.6, 4.7, 4.3)
- [ ] GitHub API CLI tool (4.3, 4.6, 4.4, 4.8)

---

## Stage 5: Testing (1 week)

- [ ] **5.1** `pytest`: writing tests, fixtures, parametrized tests, mocking (`unittest.mock`)
  - Video: https://www.youtube.com/results?search_query=pytest+tutorial+python+beginners
  - Docs: https://docs.pytest.org
- [ ] Add tests to your Stage 4 projects

---

## Stage 6: DevOps-specific libraries (2-3 weeks)

- [ ] **6.1** `psutil`: reading CPU, memory, and disk usage for monitoring scripts
  - Video: https://www.youtube.com/results?search_query=python+psutil+tutorial
  - Docs: https://psutil.readthedocs.io
- [ ] **6.2** `paramiko` (optional): running commands over SSH
  - Video: https://www.youtube.com/results?search_query=python+paramiko+ssh+tutorial
  - Docs: https://docs.paramiko.org
- [ ] **6.3** `boto3`: automating AWS (S3, EC2, IAM). Do this after you know basic AWS.
  - Video: https://www.youtube.com/results?search_query=boto3+aws+python+tutorial+beginners
  - Docs: https://boto3.amazonaws.com/v1/documentation/api/latest/guide/quickstart.html

---

## Working rules

1. Put everything on GitHub with a short README. It becomes your portfolio.
2. If you watched more than you coded this week, switch to building something.
3. Skip for now: Django, Flask, Pandas/NumPy (you'll learn those in the MLOps stage), and advanced algorithms. Learn DSA as a separate track.
4. Learn alongside Python: Linux and the command line, Git/GitHub, and basic networking.



