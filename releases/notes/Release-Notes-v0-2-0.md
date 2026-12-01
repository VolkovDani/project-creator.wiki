# Project Creator v0.2.0 — From requirements to test cases

[Русская версия](https://github.com/VolkovDani/project-creator/wiki/Release-Notes-v0-2-0-RU)

In this local, single-user release installed from source with Docker Compose, a developer can link a test case to a specific requirement revision. When the requirement changes, the assistant highlights expected results to revisit. The developer chooses which edits to apply. [Installation guide](https://github.com/VolkovDani/project-creator/blob/v0.2.0/README.en.md)

## User workflows

### Find a requirement

**Where to start:** “Requirements” → “Search requirements”.

Search for a phrase and open a result. The matching passage shows why it was found, and the card gives you the original text. [#346](https://github.com/VolkovDani/project-creator/pull/346) · [#349](https://github.com/VolkovDani/project-creator/pull/349) · [#358](https://github.com/VolkovDani/project-creator/pull/358)

Query → Matching passage → Requirement card

### Trace a wording change

**Where to start:** “Requirements” → “Requirement details” → “Requirement text history”.

Record a reason when editing. Open the history to compare the old and new wording and see which words changed. Business requirements can also carry your own identifiers. [#291](https://github.com/VolkovDani/project-creator/pull/291) · [#293](https://github.com/VolkovDani/project-creator/pull/293) · [#443](https://github.com/VolkovDani/project-creator/pull/443)

Edit and reason → Saved revision → Version comparison

### Review a summary

**Where to start:** “Requirements” → “Requirement details” → “Short summary”.

Open a summary and check it against the original. If generation failed for several requirements, retry the project's failed summaries together. [#215](https://github.com/VolkovDani/project-creator/pull/215) · [#242](https://github.com/VolkovDani/project-creator/pull/242)

Summary → Original text

### Archive a requirement

**Where to start:** “Requirements” → “Requirement details” → “Archive”. To restore: “Requirements” → “Requirements archive”.

Archive a business requirement. From the archive, restore it or separately confirm permanent deletion. [#300](https://github.com/VolkovDani/project-creator/pull/300)

Active requirement → Archive → Restore or delete

### Build the project glossary

**Where to start:** “Glossary”. From the original text: “Requirements” → “Requirement details” → select the term.

Select a term in the original or open a suggested abbreviation. Review its context, optionally request a draft definition, and save the concept. Open its mentions to find other requirements that use it. [#197](https://github.com/VolkovDani/project-creator/pull/197) · [#216](https://github.com/VolkovDani/project-creator/pull/216) · [#241](https://github.com/VolkovDani/project-creator/pull/241) · [#365](https://github.com/VolkovDani/project-creator/pull/365)

Term in context → Confirmed concept → Mentions

### Review a classification

**Where to start:** “Classification” → select a record.

Open a record and review its meaning and form. If the model has a suggestion for the current text, request an explanation. Save your choice for each axis. [#269](https://github.com/VolkovDani/project-creator/pull/269) · [#314](https://github.com/VolkovDani/project-creator/pull/314)

Record → Review meaning and form → User decision

### Revisit a pair analysis

**Where to start:** “Technical section” → “Analysis history”.

Choose a saved run and expand a pair. Check the explanation against the requirement versions used in that run and look up highlighted terms in the glossary. [#220](https://github.com/VolkovDani/project-creator/pull/220) · [#304](https://github.com/VolkovDani/project-creator/pull/304) · [#353](https://github.com/VolkovDani/project-creator/pull/353)

Run history → Requirement pair → Sources and explanation

### Map a process

**Where to start:** “Process graphs” → “Process graph (Flowchart)” → “Build process graph”.

Start a graph from project requirements and follow its progress. Open a node’s source link to inspect the requirement revision behind it. [#359](https://github.com/VolkovDani/project-creator/pull/359) · [#372](https://github.com/VolkovDani/project-creator/pull/372) · [#395](https://github.com/VolkovDani/project-creator/pull/395) · [#397](https://github.com/VolkovDani/project-creator/pull/397)

Requirements → Process diagram → Check sources

### Explore one requirement’s links

**Where to start:** “Process graphs” → “Requirement diagram (requirementDiagram)” → “Build requirement diagram”.

Open the diagram for a selected requirement. Check the cited passages at both ends of a link and export it as Mermaid or Markdown. The view indicates when evidence is insufficient. [#395](https://github.com/VolkovDani/project-creator/pull/395) · [#397](https://github.com/VolkovDani/project-creator/pull/397)

Requirement → Link and two citations → Export

### Link a test case to a requirement

**Where to start:** “Requirements” → “Requirement details” → “Test cases” → “Create test case” or “Attach existing test case”.

Create a test case from a business requirement or link an existing case. Cite the passage supporting an expected result and open it to see the exact wording in the saved revision. [#433](https://github.com/VolkovDani/project-creator/pull/433) · [#440](https://github.com/VolkovDani/project-creator/pull/440)

Business requirement → Test case → Citation in revision

### Draft and review a test case

**Where to start:** “Test cases” → “Create test case” → “Draft with the assistant”. For review: “Test cases” → open a saved case → “Review saved test case”.

Ask the assistant to draft a case or review an existing one. Check suggested steps and expected results against the sources, then choose which edits to apply. [#434](https://github.com/VolkovDani/project-creator/pull/434)

Draft or existing case → Assistant suggestions → Select edits

### Review tests after a rule changes

**Where to start:** “Requirements” → “Requirement details” → “Test cases” → “Test case impact” → “Check the impact of the change” (after changing the effective revision).

Designate the new source revision as effective and open the impact review. Compare the old and new wording, then accept or reject each suggested test-case edit. [#435](https://github.com/VolkovDani/project-creator/pull/435)

New effective revision → Affected fragments → Select edits

### Review a proposal from an MCP client

**Where to start:** MCP client settings → connect the project. In the app: “Analysis” → “External proposals”.

Connect an MCP client to one project and ask it to analyze requirements. Open the saved draft under External proposals to review its source versions and limitations. Cloud sharing requires explicit selection. [#329](https://github.com/VolkovDani/project-creator/pull/329) · [#347](https://github.com/VolkovDani/project-creator/pull/347)

Project → MCP client analysis → Proposal with sources

### Connect a model for a role

**Where to start:** Terminal in the Project Creator directory → `./project-creator setup --models-configurator-dir ../models-configurator` for a sibling Models Configurator checkout. Configure model roles in `.env`.

Choose a role, compatible API endpoint, and model in the installation settings. When using Models Configurator, link it through the CLI and check the running services with `doctor`. [#235](https://github.com/VolkovDani/project-creator/pull/235) · [#309](https://github.com/VolkovDani/project-creator/pull/309) · [#327](https://github.com/VolkovDani/project-creator/pull/327)

Model role → Connection → Service check

### Set chat model token limits

**Where to start:** “Technical section” → “Model token limits”.

Open the token limits page, check the selected model’s supported range, and save its settings. [#432](https://github.com/VolkovDani/project-creator/pull/432) · [#437](https://github.com/VolkovDani/project-creator/pull/437)

Model → Supported range → Saved limits

## Background processing and list updates

- After a restart, background analysis claims jobs, recovers interrupted runs and activates pending replacements only in workspaces enabled by the current token configuration. The same scope applies to automatic history cleanup. [#445](https://github.com/VolkovDani/project-creator/pull/445)
- If the last subscriber disconnects before a change notification is delivered, the client marks affected lists stale. Reopening them fetches fresh data. [#444](https://github.com/VolkovDani/project-creator/pull/444)

## Quality of assistant suggestions

In a fixed evaluation of test-case drafting and review, Qwen2.5 7B passed 2 of 6 scenarios and YandexGPT 5 Lite 8B Instruct Q4_K_M passed 0 of 6. In a separate impact review of four synthetic cases, Qwen2.5 7B suggested edits with accurate citations for both affected cases and left the unchanged and ambiguous branches untouched. These results apply to the examples evaluated. Before saving, check suggested steps, expected results and citations against the requirement revision. [Drafting and review](https://github.com/VolkovDani/project-creator/pull/434) · [Impact review](https://github.com/VolkovDani/project-creator/pull/435)

## Hardware compatibility

GPU and NPU confirmations apply to individual combinations of hardware, driver and runtime. [Hardware reports](https://github.com/VolkovDani/project-creator/issues/22)

[Releases](https://github.com/VolkovDani/project-creator/wiki/Releases)
