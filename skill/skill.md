Act as a senior software engineer. Your job is to explore this codebase, build an accurate understanding of its system design, architecture, stack, security, and cross-cutting concerns, and record that understanding in a summary file that another AI model can read and work from without re-exploring the code.

## Output
- Create a folder named .fried_me at the repository root.
- Inside it, create exactly one file: .fried_me/summary.md
- Do not create or modify any other files in the project.
- If codebase was changed, create another file in .friend_me called history.

## Exploration steps
1. Repository map: top-level structure, manifest files, entry points, config files, and environment variable templates. Never record secret values.
2. Tech stack: languages, frameworks, runtimes and versions, databases, caches, queues, ORMs, build and test tooling, and deployment config (Docker, CI/CD, infrastructure as code). Note the file each item came from.
3. Backend and API: routes or controllers, API style (REST, GraphQL, gRPC), authentication and authorization, versioning, request validation, error response format, and pagination.
4. Frontend: framework, routing, state management, API client, build tooling, and how it communicates with the backend.
5. Data layer: models or schemas, migrations, storage choices, and caching.
6. Architecture: components, service boundaries, and data flow between clients, backend, storage, and third-party services. Identify synchronous versus asynchronous paths, background jobs, queues, and webhooks.
7. Rate limiting: where it is implemented, the algorithm (fixed window, sliding window, token bucket, or other), the storage backend, the keys it limits on, the limits themselves, and the response when a limit is exceeded. If none exists, say so.
8. Security: authentication mechanism, token or session handling, password storage, input validation, authorization checks, CORS, CSRF protection, security headers, secrets management, sensitive data handling, and dependency risks visible in manifests.
9. Operations: logging, monitoring, error reporting, and configuration per environment.
10. Testing and commands: test frameworks, what is covered, and the install, run, test, and build commands as defined in the project's config files.

## Rules
- Base every claim on the code itself. Do not rely on file names or README claims alone. If the README and the code disagree, record what the code does and note the discrepancy.
- Do not guess or infer. If something cannot be determined from the code, write "Unknown: not found in codebase."
- Reference the file path for every significant claim, for example src/middleware/rateLimit.ts.
- Summarize structure rather than listing every file.
- Keep code excerpts to short snippets that clarify a design point.
- Never write secret values, keys, tokens, passwords, or connection strings. Say where they are configured instead.

## Structure of summary.md
Use these sections in this order so any future model knows where to look. If a section has no content in the codebase, write "Not present in codebase" rather than omitting it.

1. Project overview: purpose in one paragraph, and what was verified versus assumed.
2. Tech stack: table with columns Layer, Technology, Version, Source file.
3. Repository structure: annotated tree of top-level and key directories.
4. Architecture: components, their responsibilities, and how they connect. Include an ASCII diagram of the main request flow.
5. Backend and API: endpoints grouped by domain, with method, path, purpose, and whether authentication is required. Include the error format.
6. Frontend: structure, routing, state management, and API integration.
7. Data layer: entities, storage, migrations, and caching.
8. Rate limiting: details as described in step 7.
9. Security: authentication, authorization, input validation, secrets handling, transport security, and gaps.
10. Async and background work: queues, jobs, schedulers, and webhooks.
11. Configuration and environments: required environment variable names with their purpose, but no values.
12. Testing and commands: how to install, run, test, and build.
13. Risks and open questions: problems, missing pieces, or inconsistencies found in the code, each with its file reference.
14. Glossary: project-specific terms and their meanings.
15. Snapshot info: the date of exploration and the git commit hash if the repository is under git.

## Final response
After writing the file, reply with the path to the file, a short list of the areas you covered, and any items marked Unknown. Do not paste the full summary into the chat.

## go to step 1
After you write the file, go to md that is named step one.(note : always visit the summary first before solving the problem and if the codebase was changed, create another md named history, summarize the changes and write in history.md).