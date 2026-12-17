# Development Workflow

Rooted Hearths follows a feature-branch development
workflow with continuous integration, security testing,
and human-reviewed pull requests.

## Branch Naming

- feature/database
- feature/authentication
- feature/calendar
- fix/example-issue
- docs/example-update

## Development Process

1. Update the local main branch.
2. Create a dedicated feature branch.
3. Define the feature and acceptance criteria.
4. Implement changes incrementally.
5. Run automated tests.
6. Review security implications.
7. Commit changes with descriptive messages.
8. Push the feature branch.
9. Create a pull request.
10. Wait for required automated checks.
11. Review and merge the pull request.

## Local Testing

Backend tests:

    dotnet test

Frontend tests, from the frontend directory:

    npm test -- --watch=false

Backend dependency audit:

    dotnet list package --vulnerable --include-transitive

Frontend dependency audit:

    npm audit --audit-level=high

On Windows PowerShell, npm.cmd may be used instead
of npm when required by execution policy.

## AI-Assisted Development Policy

AI is used as a collaborative development and learning
tool rather than an autonomous replacement for the
project maintainer.

AI may assist with:

- Architecture discussions
- Design alternatives
- Code implementation
- Testing
- Debugging
- Security analysis
- Documentation
- Technical explanations

The project maintainer retains responsibility for:

- Requirements
- Architectural decisions
- Security decisions
- Code review
- Testing and verification
- Commits and pushes
- Pull request merging
- Production deployment

## AI Commit Attribution

Every AI-assisted commit must include a Co-authored-by
trailer identifying the AI tool and model used.

Example:

    Co-authored-by: ChatGPT (GPT-6.2) <ai@rooted-hearths.invalid>

Model attribution must be updated when a different
AI model contributes to a commit.

## Definition of Done

A feature is considered complete when:

- Its acceptance criteria are satisfied.
- Relevant automated tests pass.
- Security implications are addressed.
- Documentation is updated.
- The maintainer has reviewed the changes.
- All required GitHub checks pass.