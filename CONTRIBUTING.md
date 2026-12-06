# Contributing to MatterTrace
 
MatterTrace is a course project for CEN 4010. It is a prototype, so changes are not expected, but suggestions and bug reports are welcome.
 
## Set up
 
```bash
git clone https://github.com/YourAznGurl/cen4010-final-project.git
cd cen4010-final-project
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m app.main
```
 
## Run the tests
 
```bash
python -m pytest -q tests
```
 
All tests should pass before you open a pull request.
 
## Before you change anything
 
- **Use synthetic data only.** Never add real client information, credentials, or keys to the repository.
- **Keep the review rules.** Only a person may mark an entry "Checked by a person", and only an attorney may approve the timeline. If you change these rules, update the tests and the Solution Design Report.
- **Describe your change.** Say what you changed, why, and how you tested it.
 
## Report a problem
 
Open an issue with the steps to reproduce it, what you expected, and what happened.
 
