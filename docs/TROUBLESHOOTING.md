# Troubleshooting

Common issues and solutions when using opencode-architect.

## Skill Not Loading

**Symptom:** Agent doesn't seem to have DDD/ORCA knowledge, or says skill doesn't exist.

**Check:**

1. **File name must be uppercase `SKILL.md`**
   ```
   .opencode/skills/define-domain/SKILL.md  ✓
   .opencode/skills/define-domain/skill.md  ✗
   ```

2. **Folder name must match `name` field in frontmatter**
   ```yaml
   # In .opencode/skills/define-domain/SKILL.md
   ---
   name: define-domain  # Must match folder name exactly
   ---
   ```

3. **Frontmatter must have `name` and `description`**
   ```yaml
   ---
   name: define-domain
   description: "DDD methodology for extracting domain models"
   ---
   ```

4. **Check permissions in `opencode.json`**
   ```json
   {
     "permission": {
       "skill": {
         "*": "allow"
       }
     }
   }
   ```

5. **Restart OpenCode** after adding new skills

## Command Not Found

**Symptom:** `/ddd-start` doesn't appear in autocomplete or returns an error.

**Check:**

1. **File must be in `.opencode/commands/`**
   ```
   .opencode/commands/ddd-start.md  ✓
   .opencode/ddd-start.md           ✗
   ```

2. **Filename must be lowercase with `.md` extension**
   ```
   ddd-start.md  ✓
   DDD-Start.md  ✗
   ddd-start     ✗
   ```

3. **Restart OpenCode** after adding new commands

## Agent Not Invocable

**Symptom:** `@architect` doesn't respond or isn't recognized.

**Check:**

1. **File must be in `.opencode/agents/`**
   ```
   .opencode/agents/architect.md  ✓
   ```

2. **Frontmatter must include `mode: subagent`**
   ```yaml
   ---
   description: "Domain architect agent"
   mode: subagent
   ---
   ```

3. **Ensure `hidden: true` is NOT set**

4. **Check the model is accessible** - if using `github-copilot/claude-opus-4.5`, ensure your GitHub Copilot subscription has access to that model (some models require Pro+)

## Gate Blocked Unexpectedly

**Symptom:** `/ddd-orca` says domain file doesn't exist, but you think it does.

**Check:**

1. **File is in correct location**
   ```
   design/01-domain.md  ✓
   01-domain.md         ✗
   design/domain.md     ✗
   ```

2. **File is not empty** - open it and verify it has content

3. **File has required sections** - the gate may reject incomplete files. Required:
   - Ubiquitous Language section
   - At least one Bounded Context
   - At least one Aggregate with Invariants

4. **No file permission issues** - ensure the file is readable

## Agent Writes Code Instead of Design

**Symptom:** `@architect` generates TypeScript/React code instead of design documents.

**This shouldn't happen** if using the provided configuration. Check:

1. **Using the correct agent** - ensure command frontmatter has:
   ```yaml
   agent: architect
   ```

2. **Agent system prompt is intact** - check `.opencode/agents/architect.md` contains:
   ```markdown
   ## Your Prime Directive
   
   **DOCUMENTATION FIRST. CODE NEVER.**
   ```

3. **You're not in the wrong directory** - ensure you're in a project with the `.opencode/` configuration

## Model Errors

**Symptom:** "Model not found" or API errors when running commands.

**Check:**

1. **Model ID is correct** in `.opencode/agents/architect.md`:
   ```yaml
   # For GitHub Copilot:
   model: github-copilot/claude-opus-4.5
   
   # For Anthropic direct:
   model: anthropic/claude-opus-4-20250514
   ```

2. **API key/subscription has access** to the specified model

3. **Fallback option:** Edit the agent file to use a different model:
   ```yaml
   # GitHub Copilot alternatives:
   model: github-copilot/claude-sonnet-4.5
   model: github-copilot/gpt-5.1-codex
   
   # Anthropic direct alternatives:
   model: anthropic/claude-sonnet-4-20250514
   ```

## Instructions Not Loading

**Symptom:** Agent doesn't seem to have methodology context.

**Check:**

1. **`opencode.json` has instructions array:**
   ```json
   {
     "instructions": [
       "docs/methodology/ddd-overview.md",
       "docs/methodology/orca-overview.md",
       "docs/methodology/task-based-ui.md",
       "docs/workflow/gate-rules.md"
     ]
   }
   ```

2. **Files exist at specified paths**

3. **Paths are relative to project root**

## Still Having Issues?

1. **Check OpenCode version** - ensure you're on a recent version
2. **Review OpenCode docs** at https://opencode.ai/docs
3. **File an issue** with reproduction steps
