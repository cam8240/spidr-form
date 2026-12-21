I'd use **four implementation chats and one final integration chat**, with Gemini 4 Hydrogen Medium. These should build upon your existing infrastructure without duplicating capabilities.

## Execution order

| Chat | Assignment | Start |
|---|---|---|
| 1 | Autonomous coding and execution | Immediately |
| 2 | Enhanced persistent assistant | Immediately |
| 3 | AI-generated reusable tools | After Chat 1 |
| 4 | Persistent, self-updating dashboards | Immediately |
| 5 | Integration and independent verification | After all four |

Use separate Git worktrees for concurrent development.

# Shared instructions

Paste these at the beginning of each chat, followed by its assignment.

```text
Act as a senior software engineer delivering a complete, production-quality implementation within this existing application.

Inspect the repository, architecture, dependencies, existing capabilities, conventions, and tests before making changes. This application already contains extensive functionality. Identify and reuse existing infrastructure, avoid duplication, and integrate naturally with the current architecture.

Other agents are working concurrently. Restrict modifications to your assigned scope, preserve shared interfaces wherever possible, and never overwrite unrelated work.

Requirements:
- Implement the complete feature directly in the repository. Do not stop at planning, scaffolding, or a partial implementation.
- Exercise independent engineering judgment and resolve routine implementation decisions yourself.
- Prioritize maintainability, performance, security, reliability, scalability, accessibility, and minimal token consumption.
- Preserve existing functionality, user data, permissions, styling, and backwards compatibility.
- Avoid unnecessary dependencies, redundant abstractions, placeholders, and unfinished TODOs.
- Follow the existing design language and keep the interface clean and intuitive.
- Do not introduce browser-control capabilities, voice features, or MCP dependencies.

Testing and persistence:
- Inspect existing coverage and add meaningful unit, integration, regression, and end-to-end tests for all new functionality.
- Run applicable linting, formatting, type checking, builds, and test suites.
- Launch the application and exercise the actual implementation. Use available development and testing tools to inspect frontend behavior and visual quality.
- Test normal operation, edge cases, invalid inputs, failures, cancellation, persistence, concurrency, and recovery.
- Investigate failures, fix root causes, and rerun verification until successful. Never weaken tests or suppress errors to obtain passing results.
- Resolve environment and dependency issues independently where possible.
- Continue working through difficulties without prematurely returning plans, progress summaries, or incomplete results.
- Before finishing, independently review the entire diff against every requirement, identify omissions and defects, correct them, and verify again.
- Do not claim completion based solely on compilation or mocked behavior.
- Only stop when all achievable functionality is implemented and verified, or genuine external blockers prevent further progress.

Provide a concise final summary of changes, actual test results, performance considerations, dependencies, migrations, and remaining limitations.
```

# Chat 1: Autonomous coding and execution environment

This would be my highest priority. Essentially, you're building a lightweight coding agent directly into your existing Agent mode.

```text
Implement a comprehensive autonomous software development and code execution environment integrated into the existing Agent system.

The application already has a code interpreter, Canvas, projects, parallel agents, generative UI, skills, file management, and background execution. Inspect these systems thoroughly and extend their capabilities into a unified autonomous coding experience.

The objective is for users to describe software, scripts, analyses, or computational tasks in natural language and have the AI independently create, execute, test, debug, modify, and deliver working results.

1. Autonomous development

- Allow the model to create, inspect, search, modify, rename, and organize files and directories within authorized workspaces.
- Support multi-file projects, existing uploaded codebases, and newly generated projects.
- Support appropriate programming languages and runtimes available within the deployment environment, prioritizing Python, JavaScript, and TypeScript.
- Allow permitted dependency installation, compilation, execution, and testing.
- Provide structured feedback from execution, including stdout, stderr, exit status, diagnostics, and generated files.
- Allow the agent to inspect existing code before modifying it.
- Prefer targeted edits over unnecessary full-file rewrites.
- Support persistent development environments and project-specific dependencies.

2. Autonomous execution loop

Implement a reliable workflow allowing the agent to:
- Interpret requirements and inspect available resources.
- Develop an implementation plan appropriate to task complexity.
- Create or modify the necessary files.
- Execute the implementation.
- Inspect actual results and errors.
- Diagnose issues and iteratively correct them.
- Create and run meaningful tests.
- Verify the finished result against the original request.
- Deliver working outputs and relevant artifacts.

Continue until completion, cancellation, genuine blockers, or configured resource limits. Detect repetitive failures and use alternative approaches instead of repeating unsuccessful actions.

Avoid unnecessary orchestration for simple coding questions. Distinguish requests for explanations from requests requiring actual execution.

3. Workspace and user interface

Integrate naturally with existing Canvas and project interfaces.

Provide:
- File explorer and multi-file editing.
- Syntax highlighting.
- Live execution output and terminal-style logs.
- Changes, diffs, version history, and rollback.
- Run, stop, retry, and test controls.
- Interactive previews for supported generated applications.
- Persistent workspace restoration.
- Downloadable individual files and complete project archives.
- Clear progress reporting during autonomous work.

Reuse existing interfaces wherever available. Avoid adding a separate top-level execution mode.

4. Execution infrastructure

Provide a secure, isolated environment suitable for executing untrusted generated code.

- Isolate users, projects, files, processes, and dependencies.
- Prevent access to host credentials, application secrets, unauthorized files, internal services, and other users' data.
- Enforce CPU, memory, storage, process, execution-time, and output limits.
- Restrict network access and dependency installation according to policy.
- Support cancellation, process cleanup, workspace expiration, and recovery.
- Never silently fall back to unrestricted host execution.
- Ensure generated application previews remain isolated from the main application's privileges.

5. Integration and efficiency

- Reuse existing tool calling, agent orchestration, persistence, permissions, and background execution.
- Support parallel agents working on compatible independent subtasks without conflicting writes.
- Provide reusable execution interfaces for future AI-generated tools.
- Avoid repeatedly injecting entire codebases and terminal logs into model context.
- Implement efficient file retrieval, output truncation, relevant diagnostics, and dependency caching.
- Track execution duration, resource consumption, retries, and failures.

6. Verification

Test realistic end-to-end scenarios including:
- Generating and executing a Python data-processing script.
- Creating a multi-file application from a natural-language prompt.
- Modifying an existing uploaded project.
- Diagnosing and fixing deliberately introduced compilation and runtime errors.
- Generating and running automated tests.
- Producing downloadable working artifacts.
- Restoring a workspace after restart.
- Cancelling long-running execution.
- Handling resource exhaustion and unauthorized access attempts.
- Concurrent execution across isolated users and projects.

Verify actual generated outputs and application behavior. Complete the implementation, correct discovered issues, and document required runtime or deployment configuration.
```

# Chat 2: Enhanced persistent personal assistant

This should improve the existing assistant's intelligence, initiative and usefulness.

```text
Substantially enhance the existing persistent personal AI assistant into a proactive, context-aware personal assistant capable of managing ongoing responsibilities and helping users organize their daily activities.

Inspect all existing assistant functionality before implementation. The application already supports persistent conversations, memory, integrations, background execution, scheduled workflows, monitoring, generative UI, and agent capabilities. Extend and connect these systems without duplicating them.

1. Personalized daily briefing

Implement configurable daily and on-demand briefings combining authorized information from:
- Email.
- Calendar.
- Microsoft Teams.
- Existing tasks and reminders.
- Upcoming deadlines.
- Outstanding commitments.
- Relevant projects and recent conversations.

Prioritize important information, summarize related events together, identify scheduling conflicts, and provide actionable recommendations. Avoid overwhelming users with repetitive or low-value information.

Support interactive briefing components through the existing generative UI.

2. Commitment and follow-up tracking

Allow the assistant to identify and maintain:
- Explicit commitments and promises.
- Deadlines and responsibilities.
- Messages requiring responses.
- Requests awaiting replies.
- Outstanding decisions.
- Unresolved tasks.
- Potentially overdue obligations.

Associate each item with its original source, relevant individuals, dates, status, and confidence.

Distinguish confirmed responsibilities from inferred possibilities. Allow users to confirm, dismiss, modify, snooze, or complete items. Detect when subsequent information resolves an existing commitment.

3. Meeting intelligence

Before upcoming meetings, gather authorized relevant context, including previous discussions, related documents, attendees, outstanding action items, and recent developments.

Generate concise preparation summaries, suggested discussion points, and relevant questions.

After meetings, use available notes or transcripts to identify decisions, follow-up items, and responsibilities. Do not invent meeting content or outcomes.

4. Proactive intelligence

Implement configurable initiative levels:
- Passive.
- Informational.
- Proactive.
- Authorized autonomous execution.

Enable the assistant to identify meaningful developments and suggest useful actions without requiring explicit prompts for every observation.

Implement relevance scoring, urgency prioritization, deduplication, notification grouping, quiet hours, configurable interruption thresholds, and user feedback.

Prevent notification fatigue and unnecessary model calls. Avoid repeatedly surfacing dismissed or unchanged information.

5. Assistant management

Enhance the existing interface with appropriate management capabilities for:
- Daily priorities.
- Upcoming events.
- Open commitments.
- Pending approvals.
- Active responsibilities.
- Suggested actions.
- Assistant personality and preferences.
- Monitoring and notification preferences.

Integrate with existing memory, activity history, scheduling, and approval interfaces. Reuse existing functionality instead of creating competing management systems.

Allow users to understand why the assistant surfaced an item and which sources support it.

6. Personalized learning

Learn useful preferences from explicit feedback and confirmed recurring behavior. Suggest reusable workflows when repeated tasks are identified.

Maintain editable preferences and avoid treating uncertain inferences as established facts.

Adapt recommendations to previously accepted, rejected, dismissed, and completed suggestions.

7. Reliability and efficiency

- Prefer incremental synchronization, event-driven processing, deterministic filtering, and batching.
- Avoid unnecessary continuous inference.
- Maintain strict per-user isolation and source permissions.
- Treat external content as untrusted data.
- Preserve authorization requirements for external actions.
- Prevent duplicate actions following retries or restarts.
- Handle expired credentials, unavailable integrations, stale data, deleted sources, and changed meeting schedules.
- Maintain configurable execution and notification budgets.

8. Verification

Test realistic scenarios involving incoming messages, changed deadlines, calendar conflicts, unanswered requests, completed commitments, duplicate events, recurring meetings, quiet hours, notification suppression, source deletion, and application restarts.

Verify correct prioritization and persistence, and ensure the assistant remains useful without excessive interruptions or inference costs.

Do not send real messages or perform consequential external actions during testing without explicit authorization.
```

# Chat 3: AI-generated reusable tools

Start this after the coding environment is integrated. This could become one of your application's biggest differentiators.

```text
Implement a self-extending, user-controlled tool system allowing the AI to create, execute, validate, save, discover, and reuse custom tools when existing capabilities cannot efficiently accomplish a task.

The application already contains skills, tools, an autonomous coding environment, agent execution, persistent variables, workflows, and permissions. Inspect and reuse these systems.

Distinguish generated tools from existing skills. Skills provide specialized instructions and resources. Generated tools should provide versioned, executable functionality with structured inputs and outputs.

1. Dynamic tool creation

Allow the agent to recognize when:
- Existing tools cannot accomplish the requested task.
- A deterministic function would be more reliable than repeated inference.
- A recurring operation could benefit from reusable executable functionality.
- A previously completed coding task could become a reusable tool.

Search existing tools before generating new ones. Prevent unnecessary duplicates and avoid creating permanent tools for trivial one-off tasks.

Allow explicit user requests to create, modify, and save custom tools.

2. Tool definitions

Each generated tool should have:
- Unique identifier and version.
- Name and concise description.
- Defined purpose and appropriate usage conditions.
- Typed input and output schemas.
- Executable implementation.
- Required dependencies and runtime.
- Explicit permission and resource requirements.
- Associated automated tests.
- Validation status.
- Creation and modification history.
- Ownership and visibility.
- Execution statistics and failure history.

Use structured schemas compatible with the existing tool registry and supported model providers.

3. Generation and validation pipeline

Implement a workflow where the agent:
- Determines requirements and checks existing capabilities.
- Designs structured inputs and outputs.
- Generates the implementation.
- Creates representative tests.
- Executes the implementation in the existing isolated coding environment.
- Tests valid inputs, invalid inputs, boundary conditions, and relevant failure cases.
- Identifies and corrects defects.
- Verifies actual results independently of generated assertions where practical.
- Presents the tool for approval before permanent registration.

Allow temporary tools to be used within authorized execution environments without automatically granting long-term permissions.

4. Tool discovery and reuse

- Integrate generated tools into existing model tool selection.
- Retrieve relevant tools dynamically based on the current task.
- Avoid permanently injecting every generated tool definition into model context.
- Prefer existing validated tools over regenerating equivalent code.
- Support use across authorized conversations, projects, assistants, and workflows.
- Maintain accurate tool descriptions and support compatibility checks.

5. Management interface

Extend the existing tools or skills management interface to support:
- Viewing generated tools.
- Reviewing source code and permissions.
- Example inputs and outputs.
- Manual execution with structured parameters.
- Editing and retesting.
- Enabling and disabling.
- Version history and rollback.
- Export and deletion.
- Usage and reliability statistics.

Allow users to promote appropriate generated scripts and project functionality into reusable tools.

6. Security and reliability

- Execute generated tools through the existing isolated execution infrastructure.
- Apply least-privilege permissions and explicit capability declarations.
- Prevent generated code from directly accessing application credentials, internal services, or unauthorized data.
- Do not allow tools to grant themselves additional permissions or silently modify their trusted status.
- Require revalidation and appropriate renewed approval when implementations or permissions change.
- Enforce execution limits, dependency restrictions, output validation, cancellation, and audit logging.
- Disable or flag repeatedly failing tools.
- Preserve previous working versions during failed updates.

7. Verification

Demonstrate the complete lifecycle using several different tools, including:
- A custom mathematical or engineering calculation.
- A structured data transformation.
- A document-processing utility.
- A reusable comparison or analysis function.
- A tool receiving invalid inputs.
- A failing implementation requiring automated correction.

Verify generation, execution, validation, approval, registration, discovery in a new conversation, reuse, modification, version rollback, persistence after restart, permission enforcement, and deletion.

Confirm that future conversations can actually discover and execute saved tools without regenerating their implementations.
```

# Chat 4: Persistent, self-updating dashboards

This builds directly on your generative UI, Canvas and scheduled workflows.

```text
Implement persistent, interactive, self-updating dashboards that users can create, modify, and manage through natural-language conversations.

The application already has generative UI, Canvas, persistent variables, workflows, scheduling, projects, code execution, data integrations, and file management. Reuse these capabilities to create a unified dashboard experience without duplicating rendering or scheduling infrastructure.

The objective is for users to describe a dashboard conversationally, receive a working interactive dashboard, save it, and have it remain accurate as its underlying data changes.

1. Natural-language creation

Support requests such as:
- Create a dashboard showing my meetings, unread emails, and upcoming deadlines.
- Build a dashboard from this spreadsheet and update it whenever the file changes.
- Show project progress, outstanding tasks, and weekly completion trends.
- Create an interactive engineering dashboard from these measurement files.
- Track these metrics over time and highlight significant changes.

Allow conversational modifications to existing dashboards without unnecessarily regenerating unaffected components.

2. Persistent dashboard architecture

Create durable, versioned dashboard definitions containing:
- Layout and component hierarchy.
- Data sources and references.
- Queries and transformations.
- Calculated values.
- Filters and configurable parameters.
- Refresh policies.
- User-defined thresholds.
- Interactive state.
- Permissions and ownership.
- Historical snapshots where appropriate.

Store definitions separately from dynamically retrieved data so dashboards can refresh without requiring model regeneration.

3. Interactive components

Extend the existing generative UI renderer with appropriate dashboard capabilities:
- Responsive and rearrangeable layouts.
- Resizable widgets.
- KPI cards and calculated metrics.
- Interactive charts and tables.
- Historical trends.
- Date ranges and filters.
- Search and sorting.
- Drill-down views.
- Progress indicators.
- Conditional formatting.
- Cross-component filtering.
- Configurable thresholds and alerts.
- Source references and last-updated indicators.

Allow users to edit dashboards through direct interaction and natural language.

4. Data and refresh infrastructure

Support authorized data from:
- Uploaded files and spreadsheets.
- Existing project data.
- Persistent variables.
- Calendar, email, and Teams integrations.
- Existing databases and permitted APIs.
- Workflow outputs and tool results.
- Generated tools when available.

Implement manual refresh, scheduled refresh, event-driven refresh, and refresh-on-open where appropriate.

Prefer deterministic queries and transformations over repeated LLM calls.

Implement incremental updates, caching, deduplication, batching, configurable refresh intervals, and efficient rendering. Prevent unnecessary background activity for inactive dashboards.

5. Historical monitoring

Where enabled, preserve historical measurements and support:
- Comparisons against previous periods.
- Trend calculations.
- User-defined target values.
- Significant-change detection.
- Threshold-based notifications.
- Historical snapshots and appropriate retention policies.

Integrate notification and monitoring behavior with existing assistant and workflow systems.

6. User experience

Integrate dashboards naturally into the existing Canvas, projects, or artifact management interface.

Support:
- Creating and saving dashboards.
- Reopening existing dashboards.
- Renaming, duplicating, editing, and deleting.
- Version history and rollback.
- Manual and automatic refresh.
- Appropriate exports.
- Loading, empty, stale, unavailable, and partial-failure states.
- Responsive desktop and mobile layouts.
- Light and dark themes.

Avoid unnecessary top-level navigation changes.

7. Reliability and security

Validate dashboard definitions, transformations, data references, and component properties.

Preserve data-source permissions during creation and every refresh. Handle revoked access, expired credentials, missing files, changed schemas, unavailable integrations, and partial data gracefully.

Never represent stale or unavailable information as current.

8. Verification

Create and fully test representative dashboards using static files, changing datasets, persistent variables, scheduled updates, and connected-source fixtures.

Verify conversational creation, editing, component interaction, filtering, cross-component updates, persistence after restart, automatic refresh, historical comparisons, failure recovery, and correct source authorization.

Measure rendering performance and confirm ordinary refreshes do not unnecessarily invoke the LLM.
```

# Chat 5: Final integration and independent verification

Run this in a completely fresh chat after merging all four implementations.

```text
Perform an independent, comprehensive engineering review and production-readiness assessment of the following newly implemented features:

1. Autonomous coding and isolated execution environments.
2. Enhanced persistent personal assistant.
3. AI-generated reusable tools.
4. Persistent, self-updating dashboards.

Do not assume previous agents implemented requirements correctly or that existing passing tests demonstrate completeness.

Inspect the actual code, architecture, database changes, execution environments, interfaces, permissions, dependencies, and tests. Identify incomplete implementations, duplicated functionality, integration conflicts, unnecessary complexity, missing verification, and regressions.

Fix confirmed problems directly in the repository.

Pay particular attention to integration between all four features. Verify realistic combined workflows such as:

- A user uploads a dataset, requests a custom analysis, and receives a working interactive dashboard.
- The agent writes and executes code, diagnoses an error, corrects it, and verifies the output.
- A successful analysis becomes an approved reusable tool.
- A subsequent conversation discovers and executes that saved tool.
- A dashboard uses the saved tool to process updated data.
- The persistent assistant detects a meaningful change in dashboard results and sends an appropriate internal notification.
- Scheduled processing continues after the user disconnects.
- The application restarts and restores workspaces, tools, dashboards, assistant state, and pending tasks correctly.

Review:
- Execution isolation and resource management.
- User and project data separation.
- Authentication, authorization, and approval enforcement.
- Generated code and tool validation.
- Data integrity and database migrations.
- Concurrency, cancellation, retries, and recovery.
- Background scheduling and duplicate prevention.
- Context construction and token efficiency.
- Performance, memory usage, storage growth, and dependency management.
- UI consistency, responsive behavior, usability, and accessibility.
- Compatibility with all existing modes, models, integrations, Canvas, projects, skills, workflows, and generative UI.

Run the complete applicable automated test suite, linting, formatting checks, type checking, production builds, and end-to-end verification.

Launch the application and inspect actual functionality. Exercise representative workflows using real execution environments and controlled test data. Add missing regression tests and verify meaningful failure scenarios.

Continue investigating, implementing corrections, and rerunning verification until all achievable requirements are satisfied. Do not stop after identifying problems. Fix them.

Do not weaken existing tests, disable checks, fabricate results, or report unverified functionality as working.

Conclude with a concise production-readiness report containing:
- Feature completion status.
- Issues discovered and fixed.
- Actual test counts and results.
- Integration scenarios verified.
- Performance and resource observations.
- Remaining genuine blockers or limitations.
- Any necessary deployment and configuration changes.
```

## Recommended model settings

| Chat | Model effort |
|---|---|
| Autonomous coding | Medium initially, High if necessary |
| Personal assistant | Medium |
| Generated tools | Medium initially, High if necessary |
| Dashboards | Medium |
| Final integration | High |

The most important architectural decision across these four features is **sharing the same execution infrastructure**. Your coding agent writes and validates functionality, your tool system makes it reusable, your dashboards visualize its results, and your assistant monitors and acts upon those results.

That combination is where I expect the biggest improvement in your application.
