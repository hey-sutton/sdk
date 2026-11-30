---
name: sutton-docs
description: >-
  Find the right Sutton documentation through the Sutton MCP server: the public Help Center,
  the GraphQL schema, document layout and CSV import references, and host capabilities. Use when
  the user asks how something in Sutton works, before a workflow you haven't done, or before
  writing GraphQL, a document layout or an import file.
metadata:
  app-builder: skip
---

# Sutton docs

The Sutton MCP server carries its own documentation. Pick the source by the question, read
the smallest piece that answers it, and never load a whole schema into context.

## Which source answers what

| Question | Source |
| --- | --- |
| What does this page, field or concept mean in Sutton? Setup or troubleshooting? | `help-center://search/{query}` |
| What fields does a type have? Which query or mutation exists? | `graphql-schema://index`, then `graphql-schema://type/{TypeName}`, or `graphql-schema://search/{query}` |
| What can a custom document layout bind to? | `document-layouts://{documentType}`, before writing `layoutJson` |
| What columns does a CSV import need? | `import-columns://{fileType}`, before building the CSV |
| What can an app ask the host to do (scan, print, download)? | The `getHostCapabilities` tool |
| How do I build or publish a Sutton app? | The `sutton-app` skill |

## Rules

- Docs explain Sutton. They never hold the user's data. For "how many", "which" or "show me",
  use the data tools.
- The Help Center is public and general. When it and the API disagree, the API is right for
  this organization.
- When a tool's description lists steps in order, follow that order. Workflows such as shipping
  a sales order need ids from earlier steps.
- If your client can't read MCP resources, the sources above that are resources are out of reach.
  Use the tools' own descriptions and the public Sutton Help Center website instead, and say
  which reference you couldn't open.
- If no source answers, say so and say where you looked. Don't guess at a field or a workflow.
