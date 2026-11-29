# Contributing Guidelines

Thank you for considering contributing to this project! By participating, you agree to follow these guidelines.

## How to Contribute

1. **Fork the repository** – Click the *Fork* button at the top of the repository page.
2. **Clone your fork** –
   ```bash
   git clone https://github.com/<your-username>/my-agent-demo.git
   cd my-agent-demo
   ```
3. **Create a new branch** – Use a descriptive name for your changes.
   ```bash
   git checkout -b <branch-name>
   ```
4. **Make your changes** – Follow the existing code style and add tests where appropriate.
5. **Commit your changes** – Write clear, concise commit messages.
   ```bash
   git add .
   git commit -m "Brief description of the change"
   ```
6. **Push to your fork** –
   ```bash
   git push origin <branch-name>
   ```
7. **Open a Pull Request** – Go to the original repository and click *New pull request*. Provide a descriptive title and explain the changes.

## Code Style

- Use **PEP 8** style for Python files.
- Keep line length to a maximum of 88 characters.
- Include docstrings for all public functions and classes.
- Run `flake8` and `black --check .` before committing.

## Testing

- Add or update tests in the `tests/` directory.
- Ensure all tests pass locally:
  ```bash
  pytest
  ```
- CI will run the test suite on every PR.

## Reporting Issues

If you encounter a bug or have a feature request, please open an issue before submitting a PR. Provide a clear description, steps to reproduce (if applicable), and any relevant screenshots or logs.

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (see `LICENSE`).

---

Happy coding!