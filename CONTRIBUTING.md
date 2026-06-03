# 🤝 Contributing to sql-dev-notes

Thank you for considering a contribution! This project aims to be the **single best free SQL & database learning resource**. High-quality, beginner-friendly, accurate content is the priority.

## 📋 Ground Rules

1. **Accuracy first.** Verify SQL against a real database engine before submitting.
2. **Beginner-friendly tone.** Explain the simple version first, then go deep.
3. **Follow the topic format.** Every topic note must use the 10-section structure in [`TOPIC-TEMPLATE.md`](./TOPIC-TEMPLATE.md).
4. **Consistent style.** Clean Markdown, fenced SQL code blocks, Mermaid for diagrams, tables where useful.
5. **No plagiarism.** Write in your own words. Cite specs/docs when needed.

## 🧱 Topic Format

Every topic file **must** contain these 10 sections in order:

```text
# Topic Name
## Difficulty Level
## 1. Basic Definition
## 2. Simple Explanation
## 3. Why It Is Used
## 4. Key Points
## 5. Syntax
## 6. Example
## 7. Real World Use Case
## 8. Interview Questions   (exactly 5, with answers)
## 9. Common Mistakes
## 10. Advanced Notes
```

## 🔧 Workflow

1. **Fork** the repository.
2. **Create a branch:** `git checkout -b add/window-functions` or `fix/typo-joins`.
3. **Make changes** following the format and style rules.
4. **Test all SQL** examples (DB Fiddle, SQLite Online, or a local container).
5. **Commit** with a clear message: `git commit -m "docs: add window functions topic"`.
6. **Push** and open a **Pull Request** describing your change.

### Commit Message Convention

| Prefix | Use For |
|--------|---------|
| `docs:` | New or updated notes/content |
| `fix:` | Corrections (typos, wrong SQL, broken links) |
| `feat:` | New sections, projects, tooling |
| `style:` | Formatting only |
| `chore:` | Repo maintenance |

## ✅ Pull Request Checklist

- [ ] Content follows the 10-section topic format (if it's a topic note).
- [ ] All SQL code blocks are tested and use proper fenced ```sql blocks.
- [ ] Diagrams use Mermaid where helpful.
- [ ] Tables are used for comparisons.
- [ ] Links are relative and working.
- [ ] Spelling and grammar checked.
- [ ] No duplicate content already covered elsewhere.

## 💡 Good First Contributions

- Add missing interview questions with answers.
- Add a new real-world project schema.
- Improve a diagram or add a Mermaid ER diagram.
- Fix typos or clarify a confusing explanation.
- Add database-specific notes (MySQL vs PostgreSQL behavior).

## 📜 Code of Conduct

Be kind, constructive, and respectful. We are all here to learn. Harassment of any kind will not be tolerated.

---

Thanks for helping developers everywhere master databases! ⭐
