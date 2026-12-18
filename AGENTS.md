# Writing Joanium skills

Add each new skill as a standalone Markdown file in `Joanium/`. Use a descriptive PascalCase filename and a readable name. Check the catalog for an existing skill that already solves the same problem.

## File format

Use exactly two YAML frontmatter fields, `name` and `description`. Put all instructions and examples in the Markdown body. Omit `trigger`, keyword lists and other metadata. Older files may contain triggers. Leave those files alone unless the task includes migrating them.

```markdown
---
name: Grocery List Builder
description: Combine recipes into a shopping list adjusted for servings, pantry stock and package sizes.
---

# Grocery List Builder
```

Write a specific description that helps a reader recognize when to use the skill and what it produces. Quote YAML values when punctuation requires it.

## Content quality

Make the body detailed enough for someone to complete the task without guessing how to handle common decisions.

- Identify the inputs that change the result. Explain how to handle missing or uncertain information.
- Walk through the work in a useful order. Include relevant calculations, decision rules, tradeoffs and exceptions.
- Describe the deliverable and show a realistic request with a worked response. Include another example covering a common mistake or edge case.
- Explain how to verify the result. For instance, a grocery list should cover every recipe after stock is deducted exactly once.
- Keep examples internally consistent. Protect private information and distinguish proposed actions from actions actually taken.

Before finishing, check the filename, both frontmatter fields, Markdown rendering, examples and any links you added. Recalculate numerical examples and review whether the guidance is specific to the task.
