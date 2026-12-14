# Agents and skills

A tool-independent source repository for creating, reviewing, and improving reusable AI agent roles and skills.

## Structure

```text
agents/                         Role definitions in plain Markdown
  desenvolvedor.md
  analista-de-dados.md
  designer-de-interface.md
  engenheiro-de-testes.md
skills/                         Reusable workflows in Agent Skills format
  <skill-name>/SKILL.md
README.md
```

## Agents

Agent files describe a role, its working approach, and expected handoff. There is no single configuration format shared by all AI tools, so adapt a role definition when packaging it for a specific agent platform. Keep platform-specific configuration outside these source definitions.

## Skills

Each skill is a self-contained folder with a `SKILL.md` file and YAML front matter (`name` and `description`). The skills use the open Agent Skills format. Optional supporting references, templates, or scripts can live inside the skill folder when they are useful.

Current skills:

- `desenvolvimento-orientado-por-especificacao`: work from a feature specification.
- `analise-de-dados`: analyze and validate structured data.
- `revisao-de-design-de-interface`: improve and review user interfaces.
- `engenharia-de-testes`: plan and carry out risk-based verification.
- `revisao-de-codigo`: review changes for concrete defects and risks.

## Improve safely

1. Edit the source files here.
2. Keep role and skill instructions concise, specific, and free of project-specific assumptions.
3. Review changes with realistic example tasks before distributing them.
4. Record platform-specific packaging or installation steps separately from the portable source.

Use version control to track improvements and compare revisions over time.
