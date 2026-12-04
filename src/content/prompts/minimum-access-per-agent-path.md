---
title: "Minimum Access per Agent Path"
description: "The access check an agent runs before it reads a semantic model or ships a Fabric app: which key each path needs, and what to verify before sharing."
category: fabric-guardrails
date: 2026-12-04T09:00:00Z
format: markdown
source:
  permalink: "2026/12/04/what-does-an-agent-need-to-read-your-model"
draft: false
---

Every path into a semantic model takes a different permission, and the builder's own access hides most of the gaps. Keep this next to each model's instructions page. The agent runs the section for the path it's about to use and reports back before it builds or shares anything.

```markdown
## Access Check: [Model name] in [Workspace]

You are checking access, not granting it. Change no permissions.
Report each line as PASS, FAIL, or UNKNOWN, with the evidence you used.
If a check needs an admin view you don't have, mark it UNKNOWN and say who can answer.

### 0. Which path are you on?
| You need to read        | Path                                              | Key on the model |
| Answers                 | Fabric IQ MCP, Fabric data agent, Copilot         | Read             |
| The query surface       | XMLA, executeQueries REST API, Power BI MCP       | Build            |
| The definition          | TMDL via getDefinition, INFO functions, modeling MCP | Write         |
| A Fabric app's numbers  | Semantic model connector (delegated only)         | Read; test Build |
| A Fabric app's tables   | SQL connector to lakehouse, warehouse, SQL DB     | None on the model |
Run only the section for your path.

### 1. Answers (Read)
1. The audience has Read on the model through a group, not one by one
2. Model setting "Allow any person with only read permissions to use AI"
   matches the decision for this model (it is ON by default)
3. RLS: the audience belongs to a role, or the model has no RLS
4. The model is certified or promoted, or someone signed off on AI use

### 2. The query surface (Build)
1. Build is granted to developers and analysts, not the whole report audience
2. Tenant: XMLA endpoint setting is on for the capacity (read is enough)
3. Tenant: "Semantic Model Execute Queries REST API" is on, if you use it
4. Workspace is on Fabric or Premium capacity, or PPU (no XMLA in Pro workspaces)
5. Power BI MCP endpoint tenant setting is on, if you use it (preview)
6. Remember: Build is discoverability, not security. RLS still applies.

### 3. The definition (Write)
1. Can you read the TMDL from the PBIP project in source control instead?
   If yes, use the files and skip this section.
2. Live model work happens in a dev workspace, never production
3. XMLA read-write is enabled on that capacity
4. The identity with Write is named, and it is not a shared admin account
5. Note: Write ignores RLS. Anything this identity reads, it reads in full.

### 4. Fabric app on a semantic model
1. Connector is the semantic model connector, delegated (runs as each viewer)
2. Viewer group has Read on the model
   - If queries still fail with Read, test Build and record the result
3. App was shared with the model checked, by someone allowed to share the model
4. RLS: viewer group belongs to a role, or the model has no RLS
5. License: F64 or higher, or every viewer has Pro or PPU
   (Pro workspace models always need a Power BI license per viewer)
6. Direct Lake with SSO: viewer group can read the underlying lakehouse
7. Tenant: XMLA endpoint and Execute Queries settings are on
8. Nobody was made Contributor to get in

### 5. Fabric app on a lakehouse, warehouse, or SQL database
1. Auth mode per connector is recorded: application (app owner) or delegated
2. Application: the app owner is a service account, not a person who can leave
3. Application: source RLS is evaluated as the owner, so per-user rules
   exist in the app's own data permissions
4. Delegated: viewer group can read the source item
5. Delegated lakehouse: Read on the parent lakehouse was granted separately
   (app sharing covers the SQL endpoint, not the lakehouse)
6. Any measure the app shows matches the model's definition, or the app
   reads that number from the model instead

### Every path
- Test signed in as a real member of the audience, not as the builder.
- If any line is FAIL, do not share. Report the line and the reason.
- End with the grants you would request, who can approve each one,
  and what you would need in order to be wrong.
```

## Adapting it

- **Section 0 is the decision.** Make the agent name its path before it checks anything. An agent that only needs answers has no business asking for Write.
- **"Read; test Build" is deliberate.** Microsoft's August notes say app consumers need only Read, while the connectors page still says Build. Keep the line until both pages agree, and record which one your tenant follows.
- **Section 3, item 1** is the one I'd keep even if you cut everything else. TMDL in source control gives an agent the whole model with no tenant permission at all.
- **"Nobody was made Contributor"** catches the most common fix, which quietly turns off RLS for everyone it touches.
- **Swap the group names** for your actual security groups, and add the model's owner so the agent knows who approves grants.
