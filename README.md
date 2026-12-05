# Quiz 2 Repo

This project demonstrates a simple static web application with basic HTML, CSS, and JavaScript. This is meant to simulate/demonstrate basic web functionality to serve as a base for a documentation update and workflow.

## Setup

- Clone the repository
  Open a new terminal and execut the following:
  `git clode https://github.com/sylvester196/quiz-2-repo.git`
- Find Project folder
  `cd quiz-2-repo`
- Open Project

1. Open the project in Visual Studio Code
2. Within the index.html file: use the Live Server extension to launch the website OR press Alt+L Alt+O.

## Usage

Open the website in your browser:

1. Find and click the **Click Me** button.
2. The status message will update, displaying the time the button was clicked.
3. In the browser's developer console a similar/corresponding message is logged by JavaScript.

### JavaScript API Explanation

This project uses a simple demonstration API called `window.fakeApi`

It contains a ping() method to accept a message and return the message object with the success status, the message, and a timestamp.

## Contirbution Guidelines

Team members must follow the guidelines below when interacting with the project:

1. Create a GitHub Issue

- All new features, documentations and bug fixes mus tbe submitted as Issues.
- Each Issue should have an appropriate title and description.

2. Create a Branch

- Changes must be made in a corresponding branch, not Main.
- This means using a seperate branch for each issue.
- And, use descriptive branch names, e.g. docs/readme-update or feature/navbar

3.  Commit Changes

- Clear and meaningful messages must accompany every commit; describing the work done.
- Changes should only address the issue.

4. Pull Request Submission

- Push branch to GitHub
- Open a Pull Request to merge changes to staging
- Provide menaingful description of the changes.
- Each Pull Request must resolve at leasst one Issue, and reference-close the Issue `Closes #1`

5. Review and Merge

- Pull Requests must be review by an appropriate team members (at least 1) before merging
- Once approved, merge the Pull Request into the staging branch; before Main.
