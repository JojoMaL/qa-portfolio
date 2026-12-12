# QA Portfolio

Manual QA work by Jose Mantecon.

The automated side lives in [qa_learning](https://github.com/JojoMaL/qa_learning) (Python, Playwright, pytest) and [csharp_store](https://github.com/JojoMaL/csharp_store) (C#, Selenium, NUnit). This repo is the part that comes before the code: written test cases and bug reports.

## What is here

| Folder | What it holds |
|---|---|
| [test-cases/](test-cases/) | Test cases written before running them: ID, what I test, steps, expected result, result, status. |
| [bug-reports/](bug-reports/) | Bug reports with steps to reproduce, expected and actual result, severity and evidence. |

## How I write them

One test case checks one thing, and I change one variable at a time. When a case fails, the steps say what caused it.

## Application under test

The examples are against https://the-internet.herokuapp.com/login, a public practice site by Sauce Labs.

## Using these as templates

Copy `test-cases/login-test-cases.md` for a new set of cases, or `bug-reports/BUG-001-login-fields-no-autocomplete.md` for a new bug report. That bug report file ends with the blank template.

Contact: mantecon95@gmail.com
