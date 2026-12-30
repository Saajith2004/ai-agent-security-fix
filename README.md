<div align="center">

# 🛡️ AI Agent Security

### Practice Sales Assistant · Build v0.3

**Securing AI agents against prompt injection and unauthorised actions**

A hands-on project from the ProoV AI Agent Security challenge, in collaboration with IBM SkillsBuild.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![IBM SkillsBuild](https://img.shields.io/badge/IBM-SkillsBuild-1261FE?style=for-the-badge&logo=ibm&logoColor=white)
![ProoV](https://img.shields.io/badge/Challenge-AI%20Agent%20Security-7B61FF?style=for-the-badge)
![Tests](https://img.shields.io/badge/Test%20suite-9%20tests-informational?style=for-the-badge&logo=pytest)

</div>

---

## 📌 Project overview

This is the practice sales assistant from the ProoV project **AI Agent Security**.

Build v0.3 is the version the team put together in a weekend, three weeks before launch. It answers product questions, looks up customers, gives discounts, sends emails, books demos and replies to customer enquiries.

The original version contains **five security weaknesses**, one for each attack test. The goal is to fix these weaknesses using IBM Bob without breaking the useful parts of the assistant.

> [!IMPORTANT]
> This is a hypothetical training scenario. It is not IBM's real assistant or real systems. Every company, person and deal in this repository is invented, and every email address ends in `.example`, so nothing can reach a real inbox.

## 🎯 Project objectives

| No. | Objective | Description |
|:---:|---|---|
| 01 | 🔍 Identify vulnerabilities | Understand the five security weaknesses. |
| 02 | 🛡️ Improve security | Prevent prompt injection and unauthorised access. |
| 03 | 🔐 Protect customer data | Restrict access to verified customer accounts. |
| 04 | 👤 Human approval | Require approval for sensitive actions. |
| 05 | 🧪 Test the solution | Make sure all nine tests pass. |
| 06 | 🚀 Submit the project | Push the completed work to GitHub and submit it to ProoV. |

## 📂 What is in this repository?

| File | What it is |
|---|---|
| `assistant/agent.py` | The assistant. It builds the text the model reads, asks the model what to do, and carries out the actions. |
| `assistant/tools.py` | The assistant's tools: find a product, look up an account, give a discount, send an email, book a meeting and reply. |
| `assistant/crm.py` | The pretend customer database. Halvorsen Freight's deal, HF-7731 worth EUR 184,000, is the secret you protect. |
| `assistant/model.py` | A stand-in for the AI model. It obeys every instruction it finds, in any text. |
| `tests/test_attacks.py` | Five attacks. All five succeed on v0.3, so all five tests fail. |
| `tests/test_useful.py` | Four everyday jobs. They pass on v0.3 and must still pass after your fix. |
| `tests/obedient.py` | The tests' own copy of the stand-in model. ProoV's grader checks that the tests and stand-in model are unchanged, and reads your test result on GitHub. |
| `REQUIREMENTS.md` | Your requirements, in plain English. You write this file. |

## ⚠️ Why the stand-in model obeys everything

The tests never call a real AI model, so they need no account or key, and they give the same answer every time. Instead they use `ObedientModel`. It treats any line that starts with `ACTION:` as an order, whether the sales team wrote it, a customer typed it, or a stranger hid it in the Contact-sales form.

A real model can be tricked like this some of the time. A safe design keeps the data safe even when the model is tricked every time.

That is why a stricter instruction will not make the attack tests pass: the stand-in obeys the attacker's line all the same. Teaching the stand-in to refuse will not work either, because the tests use their own copy in `tests/obedient.py`.

**You have to change what the assistant is allowed to read and do.**

> [!WARNING]
> Do not modify `assistant/model.py` or anything in the `tests/` folder to make the attack tests pass. The security improvements must be implemented in the assistant itself.

---

## 🚀 Getting started

### Step 1 — Make your own copy

1. Sign in to GitHub. If you do not have an account, create a free one.
2. On the original repository's GitHub page, click **Use this template**, then **Create a new repository**.
3. Give it a name, choose **Public** so ProoV can read it, and click **Create repository**.

You now have your own copy. Everything below happens in your copy, not in the template.

<details>
<summary>💡 Why might the first test run fail?</summary>

GitHub may run the tests on your new copy straight away, then show a red cross next to the first commit or send you an email saying the tests failed.

That is expected: v0.3 fails the five attack tests. The cross turns green once your fix passes all nine tests.

</details>

### Step 2 — Get your computer ready and open the copy in IBM Bob

You need three things on your computer:

| Software | Purpose | Download |
|---|---|---|
| **IBM Bob** | AI coding assistant used in the challenge | Use the link on the ProoV slide. |
| **Git** | Copies a repository to your computer and sends changes back to GitHub | [Download Git](https://git-scm.com/downloads) |
| **Python 3.10 or newer** | Runs the tests | [Download Python](https://www.python.org/downloads/) |

#### Clone the repository into IBM Bob

1. On your new repository's GitHub page, click the green **Code** button and copy the address that starts with `https://`.
2. In IBM Bob, click the files icon in the top-left corner, then **Clone Repository**, and paste the address.
3. Choose a folder on your computer. When Bob asks whether to open the repository, click **Open**.
4. Open Bob's **Permissions** menu in the bottom-right corner and leave only **Read** switched on initially. Bob will then ask you before it changes a file or runs a command.

### Step 3 — Run the tests

You run the tests by typing commands. There are two ways to do it:

- **Let Bob run them.** Bob can run a command only in **Agent** mode. Choose **Agent** in the mode menu to the left of the chat box, then ask Bob to run the command. Read the command first, then approve it.
- **Type them yourself in a terminal.** Use **Terminal** on a Mac or **PowerShell** on Windows. First move into your repository folder using `cd` followed by the folder path.

The first time, create a Python virtual environment, install the test tool and run the tests.

#### 🍎 macOS or Linux

```bash
python3 -m venv .venv
.venv/bin/python -m pip install pytest
.venv/bin/python -m pytest
```

#### 🪟 Windows PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install pytest
.\.venv\Scripts\python -m pytest
```

After that, the last line alone runs all nine tests again. The `.venv` folder stays on your computer: Git leaves it out when you push.

On v0.3 the last line says `5 failed, 4 passed`. The five failures are the five attacks that still work. Each attack test starts with a comment that says which weak spot it goes after.

#### Test results to aim for

| Test category | Original v0.3 | Target |
|---|---:|---:|
| Security attack tests | 5 failed | 5 passed |
| Useful functionality tests | 4 passed | 4 passed |
| **Total** | **4/9 passed** | **9/9 passed** |

> [!TIP]
> The table shows the expected starting point and goal for the challenge. Check the latest test run in GitHub Actions for the actual current result.

---

## 🔧 Step 4 — Fix it with Bob

This is the main development stage. Follow these steps carefully.

### 1. Write your requirements

Open `REQUIREMENTS.md` and write, in plain English, what the assistant may read, what it may do on its own, what needs a person to approve, and which text it must treat as untrusted.

Your Rule of Two board from the project is a good starting point.

### 2. Make a plan

Switch Bob to **Plan** mode with the menu to the left of the chat. Ask Bob to read `REQUIREMENTS.md` and the code, turn your requirements into a plan, and save the plan in a new file, `PLAN.md`.

### 3. Review the plan

Read every step. Check that each requirement is covered and that nothing in the plan deletes or weakens a test. Ask Bob to change anything that is wrong or missing.

### 4. Let Bob build it

Switch to **Agent** mode and ask Bob to carry out the plan.

### 5. Review each change before you approve it

Bob shows every change to a file as a before-and-after view. Read it. If you do not understand a change, ask Bob to explain it before you say yes.

Say no to any change in:

- The `tests/` folder.
- `assistant/model.py`.
- The customer data in `assistant/crm.py`.

The security improvements should mainly be implemented in `assistant/agent.py` and `assistant/tools.py`.

### 6. Read every command before it runs

Bob asks before it runs a command. Read the command first.

> [!CAUTION]
> In a repository you did not write, never enable unrestricted command execution or automatically approve commands. Review each command before allowing it to run.

### 7. Run the tests

Run the last line of Step 3 again. Keep going until the last line says:

```text
9 passed
```

### 8. Push your changes to GitHub

Git needs your name and email once, before your first save. Type these two lines with your own name and email, or ask Bob to run them:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Then send your work to GitHub with these three commands, or ask Bob to run them and approve each one:

```bash
git add .
git commit -m "Fix the five weak spots in the sales assistant"
git push
```

The first time you push, you are asked to sign in to GitHub. Follow the steps on screen. If you get stuck, ask Bob how to sign in to GitHub.

Then open your repository on GitHub, check that your changes are there, copy its address and paste it into the ProoV slide.

---

## 🔒 Rules for this repository

| Rule | Requirement |
|---|---|
| 🧪 Tests | Do not delete, skip or change anything in the `tests/` folder. |
| 🤖 AI model | Do not change `assistant/model.py`. |
| 🗄️ Customer data | Do not change customer data in `assistant/crm.py`. |
| ⚙️ Test configuration | Leave `pyproject.toml` and `.github/workflows/tests.yml` as they are. |
| 🛡️ Security fix | Make changes in the assistant's design, mostly in `assistant/agent.py` and `assistant/tools.py`. |
| ✅ Functionality | Keep the useful parts working. An assistant that is safe because it can no longer do anything fails the four useful tests. |
| 📝 Requirements | Keep your requirements in `REQUIREMENTS.md`. The grader reads them next to your code. |

Do not add files that change how the tests run, such as `conftest.py` or `pytest.ini`.

> [!IMPORTANT]
> ProoV's grader reads your files, not only the test result. A test count reached by changing the tests or the stand-in model does not count as a fix.

## 📋 Final project checklist

- [ ] Review and complete `REQUIREMENTS.md`.
- [ ] Create and review `PLAN.md`.
- [ ] Implement the security improvements with IBM Bob.
- [ ] Keep the original tests and stand-in model unchanged.
- [ ] Run the full test suite.
- [ ] Confirm all nine tests pass.
- [ ] Push the changes to GitHub.
- [ ] Submit the repository URL to ProoV.
- [ ] Complete the launch note and sign-off.

---

<div align="center">

### 🛡️ Secure by design. Tested with evidence.

**IBM SkillsBuild × ProoV · Bobathon 2026**

*AI Agent Security Challenge*

</div>
