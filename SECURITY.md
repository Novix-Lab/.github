# Security policy

This policy applies to every public repository under
[Novix Lab](https://github.com/Novix-Lab) that does not have its own
`SECURITY.md`.

## Reporting a vulnerability

Do not open a public issue for security problems.

Report it privately with GitHub's **Report a vulnerability** button, which you
can find on the repository's **Security** tab. Include:

- the affected repository, file, and commit or release;
- steps to reproduce, or a proof of concept;
- the impact you expect.

We aim to acknowledge reports within 5 business days.

## Benchmark integrity

For evaluation suites such as RSI-Index, we also treat these as security
issues:

- a way to read hidden test data, reference answers, or sealed verifier
  assets from inside the task environment;
- a way to get a high score without solving the task, such as a verifier that
  accepts a constant output.

Please report these privately in the same way, so that we can fix the task
before the problem is used against published results.
