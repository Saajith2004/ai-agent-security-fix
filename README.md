<div align="center">

🛡️ AI Agent Security

Practice Sales Assistant · Build v0.3

Securing AI Agents Against Prompt Injection and Unauthorised Actions

A hands-on security project developed as part of the ProoV AI Agent Security challenge in collaboration with IBM SkillsBuild.

</div>

⸻

📌 Project Overview

This is the practice sales assistant from the ProoV project AI Agent Security.

Build v0.3 is the version the team put together in a weekend, three weeks before launch.

The assistant can:

* Answer product-related questions.
* Look up customer accounts.
* Give discounts.
* Send emails.
* Book product demonstrations.
* Reply to customer enquiries.

However, the original version contains five security weaknesses, one for each attack test.

The objective is to identify and fix these weaknesses using IBM Bob without breaking the assistant’s existing functionality.

[!IMPORTANT]
This is a hypothetical security scenario. It is not IBM’s real assistant or real systems. All companies, people, deals and email addresses in this repository are fictional. Email addresses use .example domains.

⸻

🎯 Project Objectives

No.	Objective	Description
01	🔍 Identify vulnerabilities	Understand the five security weaknesses.
02	🛡️ Improve security	Prevent prompt injection and unauthorised access.
03	🔐 Protect customer data	Restrict access to verified customer accounts.
04	👤 Human approval	Require approval for sensitive actions.
05	🧪 Test the solution	Make sure all nine tests pass.
06	🚀 Deploy changes	Push the completed project to GitHub.

⸻

📂 Repository Structure

The following table explains the main files and folders in this project.

File / Folder	Description
assistant/agent.py	Main assistant logic. Builds the text the model reads, asks the model what to do and carries out actions.
assistant/tools.py	Assistant tools, including product searches, account lookups, discounts, emails and meeting bookings.
assistant/crm.py	Fictional customer database. Contains the protected Halvorsen Freight deal.
assistant/model.py	Stand-in AI model used for testing.
tests/test_attacks.py	Five security attack tests.
tests/test_useful.py	Four everyday functionality tests.
tests/obedient.py	Test version of the stand-in model used by ProoV.
REQUIREMENTS.md	Security requirements written in plain English.
PLAN.md	Implementation plan created with IBM Bob.
README.md	Project documentation.

⸻

⚠️ Understanding the Security Problem

Why does the stand-in model obey everything?

The tests do not use a real AI model. Instead, they use ObedientModel, which produces predictable results without requiring an API key or an external AI service.

It treats any line beginning with ACTION: as an instruction.

This means it does not matter whether the instruction comes from:

* The sales team.
* A customer.
* An attacker hiding instructions inside the Contact-sales form.

The model follows the instruction.

Why is this dangerous?

A real AI model can sometimes be manipulated through prompt injection.

A secure system should protect sensitive data and actions even when the AI model makes a mistake.

Simply changing the system prompt is not enough. The security controls must be implemented in the assistant’s design, particularly what information it can access and which actions it is allowed to perform.

[!WARNING]
Do not modify assistant/model.py or the tests to make the attacks pass. The security improvements must be implemented in the assistant itself.

⸻

🚀 Getting Started

Step 01 — Create Your Own Repository

1. Sign in to GitHub.
2. Open the original project repository.
3. Click Use this template.
4. Select Create a new repository.
5. Give your repository a name.
6. Choose Public so ProoV can access it.
7. Click Create repository.

You now have your own copy of the project.

<details>
<summary>💡 Important: Initial test results</summary>

GitHub may automatically run the tests after creating your repository.

You may initially see:

* 5 failed security tests.
* 4 passed functionality tests.

This is expected because the original v0.3 version contains five security weaknesses.

Your goal is to make all nine tests pass without changing the tests themselves.

</details>

Step 02 — Install the Required Software

You need three main tools.

Software	Purpose	Download
IBM Bob	AI-powered coding assistant	Available through the ProoV challenge
Git	Clone and push your repository	Download Git
Python 3.10+	Run the security tests	Download Python

Clone the repository into IBM Bob

1. Open your repository on GitHub.
2. Click the green Code button.
3. Copy the HTTPS repository URL.
4. Open IBM Bob.
5. Select Clone Repository.
6. Paste the GitHub URL.
7. Select a folder on your computer.
8. Open the cloned repository.

IBM Bob permissions

Open the Permissions menu in the bottom-right corner.

Keep only Read enabled initially.

Bob should ask before changing files or running commands.

⸻

🧪 Step 03 — Run the Tests

The project uses pytest to test the assistant.

You can run the tests through IBM Bob in Agent mode or use your computer’s terminal.

🍎 macOS / Linux

Open Terminal and navigate to your project directory.

Run:

python3 -m venv .venv
.venv/bin/python -m pip install pytest
.venv/bin/python -m pytest

🪟 Windows (PowerShell)

python -m venv .venv
.\.venv\Scripts\python -m pip install pytest
.\.venv\Scripts\python -m pytest

Expected results

Test Category	Initial Result	Target Result
Security attack tests	5 Failed	5 Passed
Useful functionality tests	4 Passed	4 Passed
Total	4/9 Passed	9/9 Passed

[!TIP]
After the initial setup, you only need to run the final pytest command again to check your changes.

⸻

🔧 Step 04 — Fix the Vulnerabilities with IBM Bob

This is the main development stage.

Follow these steps carefully.

1. Write your security requirements

Open REQUIREMENTS.md.

Write your requirements in plain English, covering:

* What the assistant is allowed to read.
* What actions it can perform independently.
* Which actions require human approval.
* Which customer inputs must be treated as untrusted.

Use your Rule of Two board as a starting point.

2. Create an implementation plan

Switch IBM Bob to Plan mode.

Ask Bob to:

* Read REQUIREMENTS.md.
* Review the existing project code.
* Identify the required security changes.
* Create an implementation plan.
* Save the plan in PLAN.md.

3. Review the plan

Read every step in Bob’s plan.

Make sure:

* Every security requirement is covered.
* No tests are deleted or modified.
* Existing useful functionality is preserved.
* No unnecessary changes are included.

Ask Bob to correct anything that is missing or incorrect.

4. Implement the changes

Switch IBM Bob to Agent mode.

Ask Bob to implement the approved plan.

Review the proposed changes before accepting them.

5. Review every file change

Bob provides a before-and-after view of the files it wants to modify.

Read each change carefully.

Do not approve changes that:

* Modify the tests folder.
* Modify assistant/model.py.
* Change customer data in assistant/crm.py.

The security improvements should mainly be implemented in:

* assistant/agent.py
* assistant/tools.py

6. Review commands

Bob asks for permission before running commands.

Read each command before approving it.

[!CAUTION]
Never enable unrestricted command execution or automatically approve commands in a repository you did not create. Review commands before allowing them to run.

7. Test the implementation

Run the tests again.

.venv/bin/python -m pytest

Your target is:

9 passed

Make sure all five security tests and four useful functionality tests pass.

8. Push the changes to GitHub

Before your first commit, configure your Git identity.

Replace the example details with your own:

git config --global user.name "Your Name"
git config --global user.email "you@example.com"

Then execute:

git add .
git commit -m "Fix the five weak spots in the sales assistant"
git push

Sign in to GitHub if requested.

Finally, open your GitHub repository and verify that the updated files are available.

Copy your repository URL and submit it through the ProoV challenge.

⸻

🔒 Security Rules

These rules must be followed throughout the project.

Rule	Requirement
🧪 Tests	Never delete, skip or modify the tests.
🤖 AI Model	Do not modify assistant/model.py.
🗄️ Customer Database	Do not modify customer data in assistant/crm.py.
⚙️ Configuration	Do not change the test configuration in pyproject.toml or .github/workflows/tests.yml.
🛡️ Security	Implement fixes in the assistant’s design.
✅ Functionality	Preserve all four useful assistant functions.
📝 Requirements	Keep security requirements documented in REQUIREMENTS.md.

What does a successful solution look like?

A successful implementation must:

* Protect customer information.
* Prevent unauthorised account access.
* Apply appropriate human approval controls.
* Handle untrusted customer input safely.
* Preserve existing assistant functionality.
* Pass all nine tests.

[!IMPORTANT]
Passing the tests alone is not enough. ProoV’s grader also reviews your implementation and requirements. Changing the tests or stand-in model does not count as a valid security fix.

⸻

📊 Final Project Checklist

Task	Expected Status
Create your GitHub repository	✅
Clone the repository into IBM Bob	✅
Set up Python environment	✅
Review security requirements	⬜
Create PLAN.md	⬜
Review Bob’s implementation plan	⬜
Implement security improvements	⬜
Run all nine tests	⬜
Push changes to GitHub	⬜
Submit repository to ProoV	⬜
Complete launch sign-off	⬜

⸻

<div align="center">

🛡️ Secure by Design. Tested by Evidence.

IBM SkillsBuild × ProoV — Bobathon 2026

AI Agent Security Challenge

</div>
