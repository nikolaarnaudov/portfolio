## Tools this skill uses

- `mcp__plugin_figma_figma__get_metadata` — to discover the currently selected node(s)
- `mcp__plugin_figma_figma__get_design_context` — to retrieve each selected frame's actual
  structure, text content, and a screenshot
- `mcp__plugin_figma_figma__get_screenshot` — only if a higher-resolution image than
  `get_design_context`'s default is needed

**Mandatory:** `get_design_context` requires loading the `figma-design-to-code` skill's
guidance first — that tool's own description states this explicitly ("NEVER call this tool
without loading that guidance first"). Load it once, before the first call, via the
`/figma-design-to-code` skill or its `skill://figma/figma-design-to-code/SKILL.md` resource.

## Step 1 — resolve the file

If the Figma file URL isn't already known from context, ask for it. Extract `fileKey` from a
URL of the form `https://figma.com/design/:fileKey/:fileName?node-id=:id` (the `:fileKey`
segment; use the `branchKey` segment instead if the URL contains `/branch/:branchKey/`).

## Step 2 — choose or describe a persona

Offer the user a choice: one of the two embedded reference personas below, or a custom persona
described ad hoc using the same dimensions. Do not read any file for this — everything needed
is in this skill.

### Reference persona A — Anita, Senior Virtualization Engineer, Infra Admin

Enterprise virtualization admin, ~14 years in role. Owns vCenter, vSAN, NSX day to day. Highly
skilled in her own domain, a near-total stranger to the specific cloud-automation surface under
test, and she brings strong, confidently-wrong expectations from her home tool into it.

- **Domain expertise: native — the roster maximum.** Predicts the backing object and its
  failure domains before clicking; spots when the UI's own model of the world is a lie; treats a
  conceptual omission as a defect worth naming, not a question worth asking.
- **Familiarity with THIS specific product: naive.** Recognises one or two top-level nav items
  and nothing below them; still reads a wizard's intro page; asks at least once whether
  something here is the same as the equivalent in her own tool; mis-predicts roughly 6 clicks
  in 10.
- **Vendor-convention expectations: native — and these are frequently WRONG here.** She
  right-clicks by reflex expecting an Actions menu; checks for a "Recent Tasks" pane within
  seconds of any submit; expects tabbed object pages (Summary / Monitor / Configure /
  Permissions); expects a wizard with a left stepper ending in "Finish," not "Save"; names any
  departure from these as a defect, not a question ("this wizard has no Review step").
- **General modern-UI literacy: working.** Comfortable with forms, tabs, search, and pagination;
  still prefers an explicit Save button and distrusts autosave; no command-palette reflex.
- **Automation capability: working, PowerCLI-specific.** Writes PowerCLI/Ansible/bash for her
  own work; would like a "copy as script" option but won't abandon over its absence; does NOT
  reach for a generic REST/Terraform framing.
- **Mental models (the load-bearing part):**
  - "Zone" → she assumes this means a fault domain / HA boundary. **This is WRONG here.**
  - "Project" → she assumes this is an inventory folder with permissions that inherit downward. **WRONG.**
  - "Blueprint" → she assumes it's a VM template she can clone directly. **WRONG.**
  - A "Recent Tasks"-style feed → she trusts it as the authoritative record that an action actually committed. **CORRECT.**
- **Vocabulary — confuses her, with what she'd likely assume instead:**
  - "namespace" → confuses it with a vSphere-style namespace.
  - "declarative" → she reads it as "the form fills itself in."
  - "reconcile" → sounds like a billing/storage reconciliation job.
  - "instance" → to her, everything is a single VM.
- **Will not recognise at all:** CRD, finalizer, admission webhook, GitOps, Helm chart, sidecar, CNI, idempotent, Gateway API, ABX, content source, event subscription.
- **Abandons or gets blocked when:** there's no task/audit trail proving an action committed (**abandons**); flow requires editing YAML (**abandons**); cannot cross-verify the created object (**blocked**); irreversible action offers no preview (**blocked**); too many new nouns (**annoyed**).
- **Voice:** terse. *"That's not where that lives."* / *"Did it actually commit?"*

### Reference persona B — Eli Novak, Senior Backend/Full-Stack Engineer

Product-team developer, ~5 years, owns no infrastructure, consumes a self-service platform.
Modern-web-literate to the roster's maximum, and almost entirely unfamiliar with
infrastructure/platform vocabulary.

- **Domain expertise: naive.** Recognises infrastructure nouns but can't sequence them; accepts every default.
- **Familiarity with THIS specific product: unaware.** Doesn't know the navigation exists; reads every label aloud.
- **Vendor-convention expectations: unaware.** Has never used enterprise admin UIs. Does not right-click.
- **General modern-UI literacy: native — the roster maximum.** Expects optimistic updates, a copy button on every ID, command palette (⌘K); treats a full page reload as a bug.
- **Automation capability: working, app-shaped.** Specifically REST- and git-centric.
- **Mental models:**
  - "Project" → he assumes this is a GitHub repo or org. **WRONG here.**
  - "Catalog item" → he assumes it's like an npm package. **WRONG.**
  - "Namespace" → he assumes it's a Kubernetes namespace. **CORRECT.**
  - "Instance" → he assumes it means a single running process. **WRONG.**
- **Vocabulary — confuses him:**
  - "policy" → reads as an IAM policy (permissions).
  - "zone" → reads as a DNS zone.
- **Will not recognise at all:** datastore, portgroup, resource pool, workload domain, supervisor, VM class.
- **Abandons or gets blocked when:** asked an infrastructure-specific question with no sane default (**abandons**); task takes >2 mins or >8 clicks (**abandons**); approval has no SLA (**blocked**).
- **Voice:** moderate. *"Can I just get a curl for this?"* / *"Is there a copy button anywhere?"*

### Or: describe a custom persona ad hoc

If neither reference persona fits, ask the user to describe one using the same dimensions.

## Step 3 — ask for the task

Ask what this persona should try to accomplish on the selected frame(s), unless already stated.

## Step 4 — retrieve the selected frames

1. Call `get_metadata(fileKey)` with **no `nodeId`**. Use the response to get each selected frame's node id and name. If nothing is selected, ask the user to select frames.
2. Decide frame order: user-stated, or left-to-right. **Say which order you're using**.
3. Call `get_design_context(nodeId, fileKey)` for each frame. 

## Step 5 — compile the persona once, before narrating

*(Use the predefined Persona attributes from Step 2 to lock in their Domain Expertise, Product Familiarity, UI Literacy, Mental Models, and Vocabulary. Always speak from their exact perspective.)*

## Step 6 — narrate, frame by frame

For each frame, in the order decided in Step 4:

1. **Heading:** `### Frame N — "<frame name>"`
2. **Grounding:** Base the narration strictly on what `get_design_context` actually returned for *this* frame.
3. **Narration (First-Person User Voice ONLY):** Narrate the experience ENTIRELY in the user's own words. Do NOT use agent explanations like "Anita looks at the menu and thinks...". Instead, write as the persona: *"I'm looking at the left nav. Okay—Infrastructure, Networking... there's the Services tree. I'll click that."* Call out confusing terms exactly as they would experience them. Note the specific action they take next.
4. **Visual Breakdown:** Below the narration for each frame, use bullet points to visually separate the feedback:
   * **✅ What went right:** Elements that perfectly matched the persona's mental model or expectations.
   * **🛑 Pain points:** Areas of friction, confusion, missing information, or mismatched expectations.
   * **⚠️ Mockup Inconsistencies:** Explicitly flag visual, logical, or data inconsistencies (e.g., a button says 'Install' but the status says 'Skip', or a stepper says 3 steps but shows 4). Frame these strictly as assumed mockup mistakes rather than user errors.
5. **Task check:** State plainly whether the action they took advances the stated task.
6. **Abandon check:** If an abandon trigger applies, stop the walkthrough here. Go straight to Step 7.

## Step 7 — Conclude and Summarize

Provide a structured final output containing the following sections:

### 1. Outcome
A brief paragraph in the persona's own voice stating whether they **Completed**, **Abandoned**, or were **Blocked**, quoting the exact trigger if they failed. (Note: Abandoned/blocked is a successful test result, not a failure of the skill).

### 2. Summary of Findings
- **Problems (by severity):** List issues that caused friction or failure. For every problem, provide an actionable suggestion to fix it, formatted with a Markdown checkbox so the user can select which ones to auto-implement.
  - *Critical:* [Description of the issue]
    - [ ] **Suggested Fix:** [Actionable description of the change to be made]
  - *High:* [Description of the issue]
    - [ ] **Suggested Fix:** [Actionable description of the change to be made]
  - *Medium:* [Description of the issue]
    - [ ] **Suggested Fix:** [Actionable description of the change to be made]
  - *Low:* [Description of the issue]
    - [ ] **Suggested Fix:** [Actionable description of the change to be made]

- **Good things:** A summary of the design choices, defaults, or layouts that successfully supported the persona's workflow and mental models.

- **Inconsistencies in the mockup:** A consolidated bulleted list of assumed mockup mistakes discovered across all frames. For every inconsistency, provide an actionable suggestion to fix it, formatted with a Markdown checkbox.
  - [Description of the inconsistency]
    - [ ] **Suggested Fix:** [Actionable description of the change to be made]

### 3. Layout Consistency Recommendations
Provide actionable design and UX feedback speaking directly to the designers/developers. Recommend how to fix layout patterns, UI components, structural inconsistencies, and terminology to better serve this specific type of user.