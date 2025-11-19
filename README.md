# commit-message-examples

## What is This?

A guide to writing clear, professional commit messages in Git. Good commit messages make it easy to understand what changed and why—something you'll appreciate when working with other developers or looking back at your code later.

## Why Does It Matter?

- Clear messages help you and your teammates understand project history
- It's a professional skill used in real-world projects
- It makes debugging and collaboration easier

## How to Use This

Look at the examples in the different branches to see good and bad commit messages. Try applying these patterns to your own projects.

## The Format (Conventional Commits)

```
<type>: <description>
```

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation
- `style` - Formatting (spaces, semicolons)
- `refactor` - Code cleanup
- `test` - Tests
- `chore` - Other changes

**Example:**
```
feat: add login button to homepage
fix: correct spelling in error message
docs: update setup instructions
```

## References & Resources

- [Conventional Commits](https://www.conventionalcommits.org/) - Official specification for adding human and machine readable meaning to commit messages
- [Git Commit Best Practices](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History) - Official Git documentation on commit messages
- [Angular Commit Message Guidelines](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#-commit-message-guidelines) - Widely adopted convention used by many projects
- [Semantic Versioning](https://semver.org/) - Understanding how commit types relate to version numbers
- [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/) - Comprehensive guide with practical tips

## Tips for Better Commits

- Keep the first line under 50 characters
- Use imperative mood: "add" not "added" or "adds"
- Explain *what* and *why*, not *how*
- Use the body to provide context for complex changes
- Reference issues or pull requests when relevant
