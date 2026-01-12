# Botsmann Knowledge Content

Educational content for the [Botsmann Knowledge Center](https://botsmann.vercel.app/knowledge).

## Structure

```
├── guides/
│   ├── beginner/           # Getting started tutorials
│   ├── intermediate/       # More advanced topics
│   └── advanced/           # Expert-level guides
└── infrastructure/
    ├── hosting-comparison/ # Self-hosted vs cloud vs serverless
    ├── model-comparison/   # AI provider comparisons
    └── cost-estimation/    # Budgeting guides
```

## Content Format

All content is written in MDX with frontmatter:

```yaml
---
title: "Guide Title"
description: "Brief description"
difficulty: "Beginner" | "Intermediate" | "Advanced"
readTime: "15 min"
author: "Author Name"
publishedAt: "2026-01-12"
tags: ["tag1", "tag2"]
prerequisites: []
category: "getting-started" | "building-bots" | "infrastructure" | "integration" | "security" | "deployment"
published: true
---
```

## Categories

- **getting-started** - First steps with AI
- **building-bots** - Creating AI assistants
- **infrastructure** - Hosting and deployment
- **integration** - Connecting with Slack, Teams, etc.
- **security** - Best practices for secure AI
- **deployment** - Going to production

## Contributing

1. Create a new directory under the appropriate category
2. Add an `index.mdx` file with proper frontmatter
3. Set `published: true` when ready to go live

## License

Content is proprietary to Botsmann.
