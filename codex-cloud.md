# Codex Cloud Setup Notes

Repository: `outgrammer/CodexCloud`

Suggested cloud environment:

- Environment name: `CodexCloud`
- Repository: `outgrammer/CodexCloud`
- Branch: `main`
- Setup script: none
- Required secrets: none
- Network: enabled, because the morning-news task must search current news

Suggested recurring task prompt:

```text
Read `prompts/morning-news.md` and execute it exactly. Return the full morning brief as the final answer.
```
