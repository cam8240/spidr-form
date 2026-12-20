I'd split this into **six implementation chats and one final integration chat** in Devin Desktop using Gemini 4 Hydrogen Medium. This should keep each agent focused, reduce context consumption, and minimize conflicting changes.

We'll retain **Standard, Thinking, and Agent modes**, along with the independent model reasoning levels. The existing sidebar stays unchanged.

## Execution order

| Chat | Assignment | Start |
|---|---|---|
| 1 | Settings redesign | Immediately |
| 2 | Chat composer and toolbar | Immediately |
| 3 | Attachment and context optimization | Immediately |
| 4 | Generative UI engine | Immediately |
| 5 | Mode and execution pipeline optimization | Immediately |
| 6 | Persistent AI assistant | After 3 and 5 |
| 7 | Integration, testing and final review | After all others |

Use separate Git worktrees or branches for concurrent agents. Merge their changes before running the final integration chat.

# Shared instructions

**Paste this at the beginning of every chat**, followed by its individual assignment.

```text
Act as a senior software engineer responsible for delivering a complete, production-quality implementation within this existing application.

First inspect the repository, architecture, dependencies, conventions, existing functionality, and relevant tests. Understand how the affected systems interact before modifying them.

Other agents are working on different features concurrently. Limit changes to your assigned scope, avoid unrelated refactoring, preserve existing interfaces wherever possible, and never overwrite or revert another agent's work. Identify shared interface changes explicitly.

Requirements:
- Implement the complete feature directly in the repository. Do not stop after planning, analysis, scaffolding, or partial implementation.
- Match existing architecture, coding conventions, and design language.
- Prefer simple, maintainable, performant solutions. Reuse existing functionality and dependencies.
- Preserve backwards compatibility, existing user data, authentication, permissions, and unrelated functionality.
- Avoid placeholders, mock production behavior, unnecessary abstractions, and unfinished TODOs.
- Address edge cases, error handling, concurrency, cancellation, security, accessibility, responsiveness, and performance where applicable.
- Make reasonable implementation decisions independently without requesting approval for routine choices.

Testing and persistence:
- Inspect existing test coverage and add meaningful tests for every new behavior and affected regression path.
- Run relevant unit, integration, and end-to-end tests, along with applicable linting, formatting, type checking, and production builds.
- For frontend changes, launch the application and use browser automation to interact with and visually inspect the actual implementation across desktop, mobile, light, and dark themes.
- Test failure states, loading states, persistence, and recovery where applicable.
- If tests fail, investigate the root cause, fix it, and rerun until successful. Do not weaken tests or disable checks to obtain passing results.
- Resolve environment and dependency issues within your authority. Continue independently achievable work if one area is blocked.
- Do not consider successful compilation alone sufficient verification.
- Before finishing, review the complete diff against every requirement, identify missed functionality, correct remaining issues, and verify again.
- Do not stop early because the task is complex, lengthy, or requires multiple implementation iterations.
- Only report completion when implementation and verification are complete, or clearly identify genuine external blockers and exactly what remains unverified.

Provide a concise final summary of changes, tests executed and their results, dependencies added, migrations, and any remaining limitations.
```

# Chat 1: Settings redesign

Based on the **left-hand drawing in your notebook**, this is a dedicated settings interface with its own navigation and content area.

```text
Redesign the entire settings interface into a modern, organized, searchable settings experience inspired by ChatGPT and contemporary desktop applications.

Do not redesign or modify the existing main application sidebar.

Implement a dedicated settings interface with:
- A spacious two-column layout on desktop.
- A left navigation panel containing a settings search field and organized categories.
- A right content panel displaying the selected category's settings.
- Clearly highlighted active navigation, consistent typography, spacing, descriptions, controls, and section separation.
- Responsive navigation that works naturally on smaller screens.
- Search across setting names, descriptions, and categories, allowing users to navigate directly to matching settings.
- Logical grouping of all existing preferences, including appearance, personalization, models, reasoning, behavior, memory, tools, integrations, privacy, and account settings where applicable.

Inspect every existing setting and ensure no functionality is lost. Identify confusing, redundant, misplaced, or missing controls and improve their organization.

Improve appearance customization, theme selection, existing toggle behavior, and destructive-action controls. Make deletion controls appropriately sized, clear, accessible, and protected against accidental activation.

Ensure preferences persist correctly across refreshes, sessions, and application restarts according to current behavior. Avoid introducing settings that have no functional implementation.

Keep the design clean, compact, consistent, and extensible so future settings can be added easily.

Verify every settings category, search behavior, preference update, persistence path, responsive layout, and existing setting affected by this redesign.
```

# Chat 2: Chat composer and toolbar

This covers the **right-hand drawing**, including the condensed controls and expanding input.

```text
Redesign the existing chat composer and its controls to minimize visual clutter, vertical space, and unnecessary interactions while preserving existing capabilities.

Implement the following:

1. Compact composer
- Default to a compact single-line message composer.
- Automatically expand vertically as text wraps or additional lines are entered.
- Transition naturally into the existing multiline arrangement when necessary.
- Apply a reasonable maximum height with internal scrolling.
- Shrink back automatically when text is removed or sent.
- Prevent text, attachments, and controls from overlapping.

2. Upload and tools
- Consolidate the separate upload and tools buttons into a single compact + control.
- Preserve direct access to uploading files without additional clicks where possible through a split control or similarly intuitive interaction.
- Support keyboard navigation, touch, drag-and-drop, and clipboard uploads.
- Display selected tools as compact removable indicators when appropriate.

3. Model and reasoning selection
- Consolidate model selection and model-native reasoning effort into a clean unified selector.
- Display the current model and reasoning selection clearly without consuming excessive space.
- Dynamically display only supported reasoning levels for the selected model.
- Preserve all existing model configuration functionality.

4. Mode selection
- Retain all three existing user-selectable modes: Standard, Thinking, and Agent.
- Keep execution modes independent of model-native reasoning effort.
- Present mode selection compactly and intuitively.
- Do not modify the underlying execution pipelines.

5. Attachments
- Display compact removable attachment previews in a dedicated area above the text input, inside the composer.
- Support multiple attachments, upload progress, errors, and retry behavior.
- Avoid excessive composer expansion or layout shifts.
- Coordinate with existing attachment backend interfaces without redesigning their implementation.

Preserve existing send, stop, keyboard shortcut, streaming, and message editing behavior. Do not modify the main sidebar.

Exercise design judgment to achieve a polished, minimal interface. Verify the actual rendered UI at different screen sizes, text lengths, attachment counts, model configurations, and execution states.
```

# Chat 3: Attachment, memory and context optimization

This is particularly important for reducing inference costs and preventing long conversations from slowing down.

```text
Perform a comprehensive review and optimization of attachment handling, conversation memory, context construction, and token efficiency.

Trace the entire lifecycle of uploaded files and conversation history from frontend selection through backend storage, model requests, and conversation restoration.

Investigate and resolve:
- Files being unnecessarily uploaded, processed, extracted, or included repeatedly.
- Attachments being injected into every subsequent request regardless of relevance.
- Duplicate conversation content, tool outputs, system instructions, or retrieved context.
- Excessive token usage, memory consumption, database operations, and network transfers.
- Context growth during long conversations and multi-step agent executions.
- Stale, missing, or incorrectly associated attachment references.

Implement an efficient architecture where:
- Uploaded files are stored and processed once where appropriate.
- Subsequent messages reference existing attachments through stable identifiers.
- Relevant attachment content is retrieved when needed.
- The model remains capable of answering follow-up questions about previous uploads.
- Large documents use appropriate retrieval, chunking, caching, or summarization strategies.
- Conversation history is managed within model-specific context budgets.
- Important instructions, recent messages, decisions, and unresolved tasks survive context reduction.
- Full original conversation history remains available to the user.
- Context construction respects provider-specific caching and native file capabilities.
- File access and retrieval remain strictly isolated between users and conversations according to existing permissions.

Avoid additional LLM calls unless justified by measurable improvements. Preserve exact source information when users require detailed analysis or quotations.

Add diagnostics for token usage, context composition, attachment reuse, and processing costs without exposing sensitive content.

Benchmark representative short and long conversations, repeated file references, multiple attachments, and agent tool loops before and after optimization. Verify actual improvements without reducing answer quality or breaking existing functionality.

Expose reusable context-management functionality suitable for the future persistent assistant. Limit frontend changes to necessary data handling. Another agent owns the composer design.
```

# Chat 4: Generative and Intelligent UI

This is the most substantial frontend and response-rendering task.

```text
Implement a comprehensive generative and interactive UI system within the existing chat application.

Read this article first:
https://openai.com/index/how-we-built-intelligent-ui/

Understand its architectural principles and adapt them to the existing application stack. Prioritize composability, expressiveness, progressive rendering, native appearance, token efficiency, and responsiveness.

Implement three primary layers:
1. An incremental response parser/compiler.
2. A response-scoped interactive runtime.
3. A native frontend component renderer.

Requirements:
- Allow the model to seamlessly combine Markdown, interactive components, visualizations, and structured information within a single response.
- Design a compact, extensible response format with validated schemas and strong visual defaults.
- Build reusable, composable primitives rather than limiting the model to predefined answer cards.

Support appropriate components including:
- Rows, columns, grids, containers, cards, dividers, headings, and badges.
- Tables, metrics, charts, timelines, diagrams, progress indicators, and mathematical expressions.
- Sliders, buttons, checkboxes, inputs, selectors, tabs, and expandable sections.
- Code highlighting, comparisons, and interactive data exploration.

Implement:
- Nested component composition.
- Local reactive state and calculated values.
- Conditional rendering, filtering, sorting, selection, and interactive updates.
- Progressive rendering as model output streams.
- Stable component identity and preservation of user interactions during streaming.
- Conversation restoration and persistence of appropriate interactive state.
- Responsive layouts, accessibility, theme compatibility, and consistent styling.
- Graceful recovery from malformed, incomplete, interrupted, or unsupported generated content.

Update model instructions so interfaces are generated selectively when they genuinely improve an answer. Preserve normal Markdown responses and avoid unnecessary output tokens, additional inference calls, and latency.

Use existing dependencies where appropriate. Evaluate libraries such as Zod, ECharts, Mermaid, KaTeX, JSON Logic, partial-json, and QuickJS or equivalents suitable for the current stack.

Prefer validated declarative interaction. If custom executable logic is necessary, isolate it in a properly restricted sandbox with execution, memory, network, and capability limits. Never execute untrusted model-generated code directly within the application.

Ensure large visualization libraries are loaded efficiently and do not unnecessarily increase initial application load time.

Test the implementation with actual representative prompts covering interactive calculators, charts, comparisons, diagrams, quizzes, nested interfaces, ordinary responses, malformed output, and interrupted streaming. Verify interactions through browser automation during and after generation.

Keep changes focused on model response generation, parsing, rendering, and related persistence. Other agents own the composer, settings, and execution pipelines.
```

# Chat 5: Standard, Thinking and Agent optimization

Since you're keeping Thinking, I'd make each mode serve a distinct purpose.

| Capability | Standard | Thinking | Agent |
|---|---|---|---|
| Native reasoning levels | Yes | Yes | Yes |
| Custom reasoning pipeline | No | Yes | As needed |
| Iterative refinement | No | Yes | Yes |
| Autonomous tool execution | No | No | Yes |
| External interactions | No | No | Yes |
| Result verification | Basic | Enhanced | Enhanced |

```text
Review, optimize, and clearly separate the existing Standard, Thinking, and Agent execution pipelines.

Retain all three user-selectable modes. Do not remove Thinking mode or automatically switch between user-selected modes.

Keep model-native reasoning effort independent of application execution modes. Preserve all supported model reasoning levels and provider capabilities.

Standard:
- Prioritize direct, low-latency model responses.
- Avoid unnecessary orchestration and additional inference calls.
- Preserve existing standard functionality.

Thinking:
- Preserve and improve the existing custom enhanced reasoning pipeline.
- Evaluate whether each processing stage materially improves response quality.
- Support appropriate problem decomposition, alternative approaches, validation, and refinement.
- Avoid redundant model calls, unnecessary repetition, and excessive context growth.
- Focus on reasoning quality without autonomous external execution.

Agent:
- Support multi-step planning, authorized tool execution, external interactions, iterative problem solving, and verification.
- Reuse beneficial Thinking capabilities when appropriate.
- Continue working toward the user's actual objective until completed, blocked, cancelled, or constrained by configured execution limits.
- Recover from tool failures, investigate errors, and try reasonable alternatives.
- Avoid prematurely returning plans or incomplete results when execution is possible.
- Avoid infinite loops, repeated unsuccessful actions, and unnecessary processing for simple requests.

Across all modes:
- Inspect existing system prompts, orchestration, model requests, streaming, context management, tool handling, and termination conditions.
- Consolidate duplicated functionality while maintaining distinct mode behavior.
- Preserve streaming, cancellation, retries, permissions, authentication, and cost accounting.
- Apply appropriate execution budgets, timeouts, and safeguards.
- Ensure accurate user-visible progress without exposing private reasoning.
- Improve provider compatibility and error handling.
- Measure latency, token consumption, inference calls, and completion quality.

Ensure the Agent engine exposes reusable execution interfaces suitable for a future persistent assistant and background tasks.

Test all modes independently across representative simple, complex, multi-step, failed-tool, interrupted, and budget-limited scenarios.

Avoid unnecessary frontend changes because another agent is responsible for the composer.
```

# Chat 6: Persistent personal AI assistant

I would give this agent the most autonomy and time. This is effectively an additional application built on your existing infrastructure.

```text
Implement a persistent personal AI assistant similar in concept to ChatGPT's dot, integrated into the existing application as its own dedicated experience.

Reuse the existing Agent engine, model integrations, tool registry, context management, authentication, streaming, and interactive UI infrastructure wherever possible.

The assistant must operate independently of ordinary chat sessions and remain capable of performing authorized background work when the user closes the application.

1. Assistant interface
- Provide a dedicated entry point without redesigning the existing sidebar.
- Maintain one persistent assistant conversation per user.
- Support proactive assistant messages, unread indicators, notifications, task status, and interactive approvals.
- Allow users to personalize the assistant's name, preferences, behavior, and monitoring settings.

2. Persistent memory
- Maintain conversation history, rolling summaries, preferences, relevant facts, decisions, commitments, outstanding tasks, and processed events.
- Retrieve relevant information efficiently without injecting the entire history into every request.
- Allow users to inspect, modify, and delete stored memories.
- Prevent duplicate, contradictory, stale, or incorrectly attributed memories.

3. Background execution
- Implement durable background workers, scheduled tasks, recurring automations, and event-driven triggers.
- Support natural-language creation, modification, cancellation, pausing, and resumption of tasks.
- Implement persistent task state, retries, deduplication, concurrency controls, crash recovery, time zones, and daylight saving handling.
- Prevent duplicate external actions after retries or restarts.

4. External integrations
- Support Outlook email, calendar, and Microsoft Teams through Microsoft Graph where available.
- Support Gmail and Google Calendar where appropriate.
- Reuse existing connectors and authentication infrastructure.
- Implement secure OAuth authorization, token refresh, revocation, least-privilege access, and connection status.
- Account for organization-specific permissions and administrator restrictions.

5. Proactive intelligence
- Monitor authorized sources for relevant changes.
- Support daily briefings, important message alerts, upcoming meeting preparation, reminders, follow-up tracking, and user-defined monitoring conditions.
- Use webhooks, incremental synchronization, deterministic filtering, and efficient scheduling before invoking LLMs.
- Avoid constant model execution, repetitive notifications, and unnecessary API costs.
- Implement quiet hours, priority levels, notification preferences, and configurable budgets.

6. Security and control
- Treat incoming emails, messages, documents, and external content as untrusted data.
- Prevent external content from changing assistant instructions or granting permissions.
- Require appropriate user authorization for sending messages, modifying external data, and consequential actions.
- Maintain strict user isolation, secure credential storage, and an auditable action history.

7. Verification
- Test scheduled execution, recurring tasks, background monitoring, restart recovery, deduplication, expired credentials, failed integrations, notification delivery, and memory retrieval.
- Verify that tasks continue when the frontend is disconnected.
- Verify that a user can return later and see the correct persistent conversation and task results.
- Use controlled integration fixtures where live credentials are unavailable. Clearly distinguish simulated verification from live verification.
- Do not perform real external actions solely for testing without explicit authorization.

Select infrastructure appropriate to the existing stack. Avoid unnecessary services and duplicated agent implementations.

Complete the frontend, backend, migrations, workers, configuration, documentation, and automated tests. Implement everything possible even if external credentials require later configuration.
```

# Chat 7: Final integration and quality assurance

**Run this in a fresh chat after merging everything.** This provides an independent review without relying on the previous agents' assumptions.

```text
Perform an independent, comprehensive production-readiness review of the entire application following several concurrent feature implementations.

The newly implemented features include:
- Redesigned settings.
- Compact chat composer and consolidated toolbar.
- Attachment handling and context optimization.
- Generative and interactive UI.
- Standard, Thinking, and Agent execution pipelines.
- Persistent personal AI assistant, memory, background tasks, and integrations.

Do not assume previous agents implemented these correctly or that passing tests prove completeness.

First inspect the actual code and changes independently. Identify unfinished functionality, integration conflicts, duplicated implementations, incorrect assumptions, architectural inconsistencies, and gaps in test coverage.

Review:
- Frontend design, usability, responsiveness, accessibility, and visual consistency.
- Backend correctness, reliability, concurrency, and error handling.
- Authentication, authorization, user isolation, and credential protection.
- Generated UI validation and execution boundaries.
- Database schemas, migrations, persistence, and backwards compatibility.
- Streaming, cancellation, retries, reconnection, and recovery.
- Memory usage, context construction, token consumption, latency, bundle size, and unnecessary API calls.
- Background scheduling, task execution, monitoring, and notification reliability.
- Dependency compatibility, dead code, duplicated logic, and maintainability.

Fix all confirmed issues directly in the repository.

Perform complete verification:
- Run the entire existing automated test suite.
- Add missing regression and integration tests.
- Run linting, type checking, formatting checks, dependency checks, and production builds.
- Start the application and perform browser-based end-to-end testing of every new feature and major existing workflow.
- Inspect actual rendered interfaces across desktop, mobile, light, and dark themes.
- Test combined workflows involving multiple newly implemented features.
- Test application restarts, interrupted requests, malformed model responses, failed tools, and unavailable integrations.
- Investigate failures, correct their root causes, and rerun affected verification.

Continue reviewing, fixing, and testing until the implementation satisfies all requirements and no known actionable issues remain within scope.

Do not disable tests, suppress legitimate errors, fabricate verification, or declare completion based on static inspection alone.

Finish with a concise production-readiness assessment containing actual test results, coverage where available, performance findings, issues fixed, remaining limitations, and any external configuration required.
```

## My recommended model allocation

| Chat | Reasoning effort |
|---|---|
| Settings | Medium |
| Composer | Medium |
| Attachments and context | Medium |
| Generative UI | Medium, escalate if necessary |
| Execution pipelines | Medium |
| Persistent assistant | Medium, escalate if necessary |
| Final integration review | Highest available if affordable |

I'd start all five initial chats on **Hydrogen Medium**, as you planned. Reserve higher reasoning for difficult architectural problems and the final independent review.

The most important thing is keeping each agent's responsibility clearly separated and requiring actual runtime verification. That will generally improve your outcome more than simply increasing reasoning effort across every chat.
