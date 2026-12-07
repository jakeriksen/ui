---
"@ui-sdk/react": patch
---

`@ui-sdk/react/agent` ships without "use client", so a Next.js route handler that imports `agentTools`, like the one in Run the Model on Your Server, gets the tool definitions instead of a client reference.
