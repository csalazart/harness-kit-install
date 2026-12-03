# Sample: the harness in action

[Versión en español](README_ES.md)

The agent runs `node init.cjs` before starting a task. The check returns `[HARNESS FAIL]`, so it
stops without touching code, explains what failed and proposes the fix.

The image is an English recreation of a screenshot from a Spanish-language session. The package
name is fictitious.

![Harness failure report: failed checks table and proposed fix commands](capture-full.png)
