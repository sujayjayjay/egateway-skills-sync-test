---
name: mcp-server-standards
description: Company standards for building an internal MCP server or custom toolkit (tool design, auth, errors, review and registration in the gateway). Use when someone is building, designing or reviewing an MCP server, or asks how to expose an internal API to AI clients.
---

# Building an internal MCP server

Use this when someone is building or reviewing an MCP server for internal use. Walk them through the standards below and apply them to their design or code.

## 1. Tools

- One tool per job a user would ask for (`create_ticket`, `get_order_status`), not one per API endpoint.
- Name tools `verb_noun` in lowercase. Split read tools from write tools so admins can allow reads and hold writes.
- The description is the prompt: say what the tool does, when to use it, and when not to. Keep it under 3 sentences.
- Every argument has a type and a description. Use enums for fixed values. Required arguments are truly required.
- List tools return a page of results with a cursor, never everything.

## 2. Auth

- No shared service keys in the server. Each call acts as the signed-in person.
- Do not build your own sign-in. Register the server in the company gateway (Custom toolkits) so people connect once with SSO, and access follows their team.
- Write tools must be safe to retry, or say clearly that they are not.

## 3. Errors

- Return errors a model can act on: what failed and what to try next ("order 123 not found; check the number or search by email").
- Never return stack traces, internal hostnames or tokens.

## 4. Before launch

1. A teammate reviews the tool list and descriptions (not just the code).
2. Try it from at least two AI clients through the gateway (for example Claude and Cursor) and check the audit log shows the calls.
3. Register it in the gateway as a custom toolkit and assign it to the teams that need it. Start with one team.
4. Add an owner and an on-call contact to the toolkit description.

## Output

When reviewing a design or code, reply with a short list: what already meets the standard, what to change (most important first), and the next step from section 4.
