# write-dev-log-skill

A Claude Code skill that turns interesting code into Medium-ready technical articles.

## Install

```bash
npx skills add chengchao/write-dev-log-skill
```

## Usage

In Claude Code, run:

```
/write-dev-log src/server.ts
/write-dev-log "how the caching layer works"
/write-dev-log recent
/write-dev-log HEAD~5..HEAD
```

The skill will:
1. Read and analyze the relevant code
2. Ask about article type, audience, and angle
3. Generate a polished markdown draft
4. Save it to `articles/drafts/`

## Article Types

| Type | Description | Length |
|------|-------------|--------|
| How I built X | Implementation walkthrough | 1500–2500 words |
| TIL | Short focused discovery | 800–1200 words |
| Deep dive | Thorough technical explanation | 2000–3000 words |
| Problem → Solution | Debugging/architecture story | 1200–2000 words |

## License

Apache-2.0
