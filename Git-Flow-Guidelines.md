## PR Best Practices

[All open PRs for the decx.press org](https://github.com/search?q=org%3Adecx-press%20is%3Apr%20is%3Aopen&type=pullrequests)

### 1. Reviewing PRs to Learn from the Code

If you’re reviewing a PR to understand the codebase better or improve your skills, focus on the following:

#### Understand the Context

- Read the PR title and description carefully. They should explain what the PR is solving.
- Check the related issue, ticket, or feature request to understand why the change was made.
- Look at the changed files to see how different parts of the codebase are affected.

#### Ask Questions
- If something is unclear, comment and ask the author. Example: _“I see this function returns nothing. Can you explain why?”_
- Look at dependencies: _“I see this function was changed—does it impact any other parts of the system?”_
- Try to predict side effects: _“Does this change affect performance or security?”_


#### Learn from Code Style and Patterns
- Observe coding conventions and best practices used.
- Note how testing is done—this will improve your ability to write reliable code.
- Study how logic is structured and broken into functions/classes.


#### Run the Code & Reproduce the Results
- If it’s a local project, try pulling the branch and running the code to see its behavior. Ensure what you see is what the PR claims.
- Use git blame or previous PRs to see why certain choices were made.


### 2. Reviewing PRs for Approval/Rejection
If you are responsible for accepting or rejecting a PR, focus on these key areas:
#### Technical Correctness
- Does the code solve the problem it claims to address? Pay careful attention to the related ticket to ensure it adequately does.
- Is it functionally correct? Are there edge cases handled?
- Does it introduce regressions or break existing functionality?

#### Code Quality & Maintainability
- Is the code readable and easy to understand?
- Are function and variable names meaningful?
- Does it follow coding style guides (e.g., linting, formatting, spacing)?
- Is it modular and reusable instead of tightly coupled?

#### Performance & Efficiency
- Does the code introduce performance bottlenecks?
- Are there unnecessary loops, excessive memory usage, or database queries that can be optimized?
- Are there print/log or debug statements that should be removed?


#### Security Considerations
- Are there hardcoded credentials, tokens, or secrets?
- Does the code sanitize user input to prevent SQL Injection, XSS, etc.?
- Are permissions and access controls correctly applied?


#### Testing & Documentation
- Are there unit tests, integration tests, or end-to-end tests?
- Do tests cover important scenarios and edge cases?
- Is the documentation updated (README, inline comments, API docs)?
- When running the tests locally, do they produce the same/adequate results? Do they all pass?

#### Provide Constructive Feedback
- **Be clear & specific:** Instead of saying “This is bad,” say “This function could be broken into smaller ones for clarity.”
- **Use suggestions:** GitHub allows suggested changes to be made inline.
- **Encourage learning:** Instead of rejecting outright, guide the author on how to improve.


### 3. Deciding Whether to Accept or Reject a PR

#### ✅ Accept the PR if:
- The code works as intended and meets all requirements.
- It’s clean, well-structured, and maintainable.
- Tests and documentation are sufficient.
- Security, performance, and edge cases are considered.

#### ❌ Reject the PR if:
- It introduces bugs, regressions, or breaks existing features.
- It lacks proper testing or documentation.
- It has major performance or security risks.
- It’s unnecessarily complex and could be simplified.


