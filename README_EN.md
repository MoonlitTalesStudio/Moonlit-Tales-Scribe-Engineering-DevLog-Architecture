

***

## Initial context and objective

I started working on this at the beginning of March 2026 with a clear objective: turn the idea of Moonlit Tales Scribe into a local‑first desktop app for long‑form writing, privacy‑focused and offline, with an Angular/Electron frontend and a Python/FastAPI backend, using the filesystem as the single source of truth and JSON files as the persistence format.
Before writing any code, I did an extensive brainstorming session with the AI to define the architecture: folder structure, file formats, project/chapter/sheet flows, data integrity requirements, and the future role of a local AI (Llama) as an on‑demand assistant rather than something that is always running. 

***

## Prototype 0.1 – 0.3.6: first endpoints and DOCX import

### Tech choices and persistence

At the beginning I had basic Python knowledge and virtually no real experience with Python backend development. 
I chose FastAPI because it was the most in‑demand solution and, more importantly, because it already offered everything I needed in a single stack (routing, Pydantic models, dependency injection, async, OpenAPI), without having to glue together third‑party libraries in a fragile way. [

For persistence I never used – nor seriously considered – SQL or NoSQL. 
From day one, the concrete choice was to rely on JSON files on the filesystem, to guarantee portability, inspectability and zero lock‑in for the user. 
The idea was simple: if a file exists on disk, it exists in the system; if it does not exist on disk, it does not exist in the system, with no mapping database that can get out of sync. 

### Functional goals of the prototype

In the 0.1–0.3.x range I wanted to build:

- a backend that would not lose chapters, with atomic writes and backup rotation  
- a “smart” import system from a single DOCX into many separate chapters in TipTap/ProseMirror JSON format  
- a first set of async endpoints that would not block the frontend  


### Persistence, atomic writes and backups

To avoid data loss I designed from the start:

- a write‑to‑temp‑file strategy,  
- then replacing the original file only after the temporary write completed successfully,  
- plus a simple three‑slot backup rotation per chapter/project. 

The goal was to always have at least three recent, recoverable versions, instead of just the last write, and to minimise the risk of truncated files in case of crashes. 

### Editor choice and ProseMirror model

On the content side I chose TipTap as the editor, so the internal working format has been ProseMirror JSON from the very beginning. 
This forced me to model the document as a tree of nodes (document, paragraphs, headings, text, marks, etc.) and to think in terms of nodes, marks and nested content already at the DOCX import stage. 

### DOCX import – my design, AI‑driven code

The most complex part of the prototype was the DOCX import, designed by me and implemented in code mostly by the AI for precision reasons, not for logic. 

I structured it as follows:

- I studied the ProseMirror schema and decided to represent it with Pydantic models, breaking the document down into separate components (top‑level nodes, text nodes, marks, etc.).  
- I analysed the DOCX XML structure and the tags used by the `python-docx` library, defining a bottom‑up parsing flow: first marks and styling, then text, then paragraphs, then chapter content, all the way up to the document.  
- I decided to use Heading 1 titles as chapter delimiters: whenever the parser encountered a new Heading 1, it would close the current chapter and start a new one.  


At that point I had the AI write the actual code because:

- it was faster and more meticulous in keeping indentation correct and in following the parsing flow I had defined,  
- it knew the XML tags and the DOCX library APIs by heart, while I would have spent a lot more time chasing those details. [

But the logic was mine: how to build the ProseMirror JSON bottom‑up, how to attach marks to their parent nodes, when to save a chapter and when to start a new one, and why it needed to behave that way. d)
Once I had the code, I tested it, re‑tested it and fine‑tuned it manually, correcting details until the import was consistent with the TipTap model. 

### Bug fixing and the role of AI

Even at this stage, I always handled bug fixing myself through manual backtracing:

- I read the logs (if they are too long, I have the AI summarise them),  
- I walk back through the call chain from the first function that receives the request to the exact point where the error originates,  
- once I have identified the line that needs changing, I may occasionally ask the AI to rewrite that specific line if I am very tired and the fix is a purely repetitive operation (for example, replacing a generic exception or adding a guard to an `if`),  
- in that case I paste the change consciously, the same way a surgeon would use a robot to perform a precise movement they have already decided.  


Here the AI is a precision tool: it does not decide the design, it executes delicate and repetitive tasks following my instructions.

### Async endpoints and first tests

In the prototype I defined one API per operation, using `async def` to avoid blocking the frontend during imports, saves and disk operations. 
At the beginning I was using `async def` even when there were no real `await` calls yet, simply because I did not fully understand the implications of async, but my goal was already to have a non‑blocking backend. 

By the time I reached version 0.3.6 I had:

- a working DOCX import,  
- the main endpoints implemented,  
- an architecture that was still fragile but complete enough to support the first integration tests and CI/CD setup with GitHub Actions and semantic versioning. 

For CI/CD I leaned on the AI as if it were a senior engineer:

- I knew I could try to configure everything on my own, but the risk was ending up with pipelines that appeared to work while not actually testing anything,  
- I preferred to have the AI generate the GitHub Actions configuration and semantic versioning setup, to start from a working, verified baseline.

From that point on I adopted a rule: I only push after the latest feature has its own specific tests, and I only merge into main after the CI passes; `fix` or `chore` commits only come after writing tests that cover the correct behaviour. 
***

## First refactor 0.4 – 0.4.6: Single Responsibility and adapter/dispatcher

### Motivation for the refactor

Once the backend had grown large enough (around 0.3.6), I realised the foundation was too shaky to integrate AI as a proper product feature. There were functions that were too large, too many generic exceptions and a level of code quality that did not inspire confidence in the medium term. 
So I decided to do a first “internal” refactor without completely changing the architecture:

- reduce function complexity  
- improve Single Responsibility  
- centralise API request handling  

 
### Split for Single Responsibility

In the 0.4–0.4.6 phase I took the largest functions and broke them down into smaller units, each with a single, clear responsibility. This improved readability and maintainability, but it did not change yet how the backend exposed APIs to the frontend. 
### Single endpoint and adapter/dispatcher

The next step was to move from many loosely consistent endpoints to a “single endpoint” model with:

- a standardised request payload coming from the frontend  
- a central handler/dispatcher which, based on that payload, decided which function to invoke  

 
I implemented:

- a mapper based on Python dictionaries to replace long `if/else` chains  
- a dispatcher acting as the single routing point for operations  

 
At 0.4.6 the situation was:

- all action handling was centralised  
- adding new operations was easy (mostly updating mappings)  
- but long‑term maintainability was still low, because the single endpoint and dispatcher were becoming a strong coupling point and a place where complexity was hidden rather than reduced  

 
Looking back, the adapter/dispatcher was a good idea to remove `if/else` and to test my ability to orchestrate actions, but it was not a scalable solution: over time the abstraction got “worn out” and started to hinder evolution, turning into technical residue rather than a useful architectural tool. 
### Frontend: Angular / Electron enters the picture

In parallel, during the 0.4.x phase, I started working seriously on the frontend with Angular and Electron:

- Angular, to have a structured, opinionated and complete framework, similar to what FastAPI is on the backend side (rather than composing a fragile React + N libraries stack)  
- Electron, to package the frontend as a desktop app while keeping the local‑first approach  

 
I set up a reactive state based on RxJS (Observable, BehaviorSubject) and, where possible, Signals, to have a push‑based UI that reacts to changes instead of driving everything imperatively. At this stage there was still no autosave, but the direction was already clear: a future save mechanism based on debounce or timers, without blocking the user or saturating the disk. 
### Block on the AI feature and decision for a full refactor

By the time I reached 0.4.6, with backend and frontend both working and a solid set of integration tests, I hit the same wall again when thinking about integrating AI as a user‑facing feature. Looking at the code, I still saw too much spaghetti, too many generic exceptions, too much coupling in the adapter/dispatcher and not enough maintainability to safely add a complex AI component. 
At that point I opted for a full refactor: I took the 0.4.6 code as “right‑hand side” reference and started with empty files on the left, rewriting the backend systematically. 
***

## Full refactor 0.4.6 → 0.5.0 / 0.5.1 / 0.5.2

### Strategy: empty file on the left, old code on the right

I set up the refactor in a deliberately drastic way:

- new, empty file on the left  
- old 0.4.6 file on the right as a reference  

 
I redesigned:

- the REST architecture  
- how resources are identified  
- path management  
- persistence  
- the structure of managers and FastAPI routers  

 
Versions 0.5.0, 0.5.1 and 0.5.2 represent the introduction of the new backend plus three rounds of fixes and refinements, starting from the push right after 0.4.6. 
### Filesystem as the Single Source of Truth

I formalised the idea that the filesystem is the Single Source of Truth (SSoT): no mapping database, no SQL/NoSQL, only JSON files describing projects, chapters and sheets. 
Key decisions:

- no intermediate tables: the resource list is generated on demand from what actually exists on disk (e.g. scanning folders and metadata)  
- if the user moves or renames files manually, it is the system that realigns itself to the disk, not the other way around  

 
This eliminates the problem of ghost records and reconciliation jobs between DB and disk, which would be inevitable in a desktop app if a database were involved.

### Absolute path as identity and zero‑trust PathResolver

To avoid fragile mappings and keep the API truly RESTful, I decided that a resource’s identity is its absolute path on disk, encoded as URL‑safe Base64. 
I introduced a `PathResolver` class with clear responsibilities:

- `encode_id(path: Path) -> str`: converts an absolute path to a URL‑safe Base64 ID, without padding, to be used in URLs and payloads  
- `decode_id(id: str) -> Path`: performs the reverse, reconstructing the real path from the Base64 ID  
- methods to resolve the project root and subfolders based on the model type (project metadata, chapters, sheets, backups, etc.)  
- logic to generate unique filenames, with numeric prefixes for ordering when multiple chapters share the same title  

 
I applied a zero‑trust security policy on paths:

- strict path validation: blocking system directories, dangerous roots and paths outside of allowed areas  
- checking the expected file extension for each model type (`.json`, `.moonlit`, etc.)  
- a dedicated lane for test paths (e.g. `pytest`, `AppData/Local/Temp`) to allow integration tests to hit the real disk without bypassing safety rails  

 
The frontend never builds paths: it treats Base64 IDs as opaque identifiers and just sends them back to the backend, which is the only part of the system that knows where files live physically. 
### Atomic chapters and lightweight metadata

In the refactor I encoded the “atomic chapter” decision:

- one file per chapter, with a recommended cap of about 5k words per text file  
- a strict separation between physical filename and logical chapter title (the title lives in the JSON and is validated by Pydantic)  

 
Advantages:

- UI performance: working with 5k words is instantaneous; working with 300k words in a single file will freeze any editor  
- integrity: if a file gets corrupted, the damage is limited to that chapter, not the whole book  
- local‑AI‑friendly: I can feed the model only the relevant chapter without exhausting memory  

 
For the dashboard I kept metadata separate from the full text:

- tiny files (about 1KB) containing only statistics and state (word count, character count, status, last modified timestamp)  
- lazy loading of full chapter contents only when the user actually opens that chapter  

 
### Atomic writes, DLP and smart backups

At this stage I simplified and hardened the atomic write strategy:

- write to a temporary file  
- then rename to the final file  
- moving away from hand‑rolled code to a dedicated atomic write library wherever possible  

 
On top of this I added a DLP layer:

- frontend‑side dirty checking: if the content has not changed meaningfully since the last saved version, the frontend does not send a save request  
- “blank page” guardrail: if a file above a certain word threshold suddenly becomes empty, the system blocks the save to avoid wiping work due to editor bugs or accidental full selects  

 
I also made backup rotation smarter:

- grandparent/parent/child scheme with three slots per chapter or project  
- rotation only when the content is actually different  
- a timer (about 5 minutes) to avoid filling backup slots with almost identical versions produced by very frequent saves  

 
### Layered REST architecture: FastAPI, ScribeManager, ProjectManager

In the refactor I dropped the single‑endpoint idea with a generic adapter/dispatcher and moved to a cleaner, strongly typed REST architecture.

Main layers:

- API Layer: separate FastAPI routers for projects, chapters and sheets, all `async def` and stateless; each endpoint uses Pydantic models (`ScribeMinimalRequest` and `ScribeResponse[T]`) to standardise inputs and outputs  
- Service Layer: `ScribeManager` as the conveyor belt between HTTP and the domain; it builds a `ScribeRequest` (model, action, Base64 project_id, typed payload), selects the right handler and always returns a `ScribeResponse[T]`  
- Domain Layer: `ProjectManager` as a Facade, plus registries (e.g. `ChapterRegistry`, `SheetsRegistry`) and enums (`ModelType`, `StatusType`); this is where business logic and filesystem consistency live  
- Infrastructure Layer: `PathResolver`, `ProjectFileSystemNew`, persistence/storage, DOCX import, atomic write handling and all disk interaction  

 
I completely removed the old central adapter/dispatcher:

- originally it centralised the mapping between endpoints and internal logic  
- over time, services started to unpack the data and only pass subsets of fields around, a clear sign that the abstraction was not fitting anymore  
- removing it and distributing responsibilities explicitly across ScribeManager, ProjectManager and PathResolver made the data flow more transparent and testable  

 
### Async where it helps, sync where it matters

I kept extensive use of async for:

- DOCX import  
- project, chapter and sheet creation  
- read and retrieval operations  
- metadata scans  

 
But I deliberately kept the final disk write for saves synchronous:

- when the user clicks “save”, the contract must be “I have actually saved”, not “I have queued your work somewhere”  
- for that reason, the disk write path is synchronous and wrapped in clear `try`/`raise`/`return` logic, while the frontend blocks conflicting actions during the save  

 
It is an explicit design choice: async as a tool, not as a dogma.

### Reactive frontend and no unnecessary WebSockets

On the frontend, in the refactor, I consolidated the approach:

- state exposed as BehaviorSubject/Observable and Signals  
- RxJS used for dirty‑checking (`distinctUntilChanged`, etc.) and to cut down redundant renders  

 
I did not introduce WebSockets because:

- the app is offline/local‑first  
- there are no real continuous streams (no multi‑user use case, no remote push notifications)  
- keeping WebSockets open would add complexity and overhead without real benefits  

 
The lack of autosave remains a known limitation, but with a clear direction: periodic or debounce‑based saves after idle intervals, built on top of the same DLP and backup infrastructure already in place. 
### Refined DOCX import and cautious use of AI

During the refactor I revisited and optimised the DOCX import:

- I continued to use the AI as a “precision robot” for particularly tricky pieces of code  
- but I based bug fixing on manual backtracing and real understanding of the codebase  

 
The AI was especially useful for:

- reading and summarising long logs  
- comparing patterns and best practices  
- writing precise snippets once I had already defined the surrounding context  

 
I did not delegate architectural control to the AI; every change ended with manual verification and tests. 
***

## Code quality, tests and scoring

To measure improvements I used Pylint and other scoring tools:

- on the prototype, Pylint runs gave a score around 6.04/10, with many warnings and weak modules (generic exceptions, non‑optimal logging, unused imports, etc.)  
- after the 0.5.x refactor, the score went up to about 9.10/10, with an intermediate run around 8.89/10  

 
There are still warnings and areas to improve, including:

- overly generic exceptions in some places  
- logging using direct f‑strings instead of lazy formatting  
- type hints that can be refined  
- residual cyclic imports and some modules weaker than others  

 
Considering it was my first time dealing with a backend of this size and using Pylint systematically, I reached these scores on my own, without previous experience on structured Python codebases. 
On the testing side, I have:

- unit tests for the service‑layer handlers (ScribeManager): with `unittest.mock`, `MagicMock` and `AsyncMock` I verify that a given `ScribeRequest` calls the correct `ProjectManager` method with the expected parameters  
- API tests with `httpx.AsyncClient` and `ASGITransport`: I send real requests to the FastAPI routers (`/api/project`, `/api/chapters`, `/api/sheets`), overriding dependencies (`get_manager`) to check both the calls and the shape of the responses (status, message, payload)  
- integration tests hitting the real filesystem via `tmp_path`: I create real projects, verify that `.moonlit` and `.json` files are created and updated, that registries reflect the actual state, and that forbidden paths are correctly blocked, including in DOCX import flows  

 
Coverage is not yet complete, and some tests are still closer to unit than true end‑to‑end, but I explicitly recognise that as a next natural step, especially for flows where paths, Base64 IDs and manager logic must stay perfectly aligned. 
***

## Conclusion

This devlog is not a list of skills, but a trace of how I designed, wrote, broke and refactored Moonlit Tales Scribe, from the 0.1 prototype to the 0.5.2 backend. From here on, every next step – autosave, integrated AI, deeper UI – builds on this concrete base: filesystem as the contract, typed APIs, automated tests and objective measurements of code quality. 


***

## Pylint – overall overview

### Overall score

| Phase           | Pylint score |
|-----------------|-------------:|
| Prototype       | 6.04/10      |
| Post‑refactoring | 9.10/10      |

 
***

## Prototype – per‑module details

### Backend API and router

| Module                                   | Score  |
|------------------------------------------|-------:|
| app/__init__.py                          | 100.00 |
| app/api/api_router.py                    | 100.00 |
| app/api/__init__.py                      | 100.00 |
| app/api/v1/__init__.py                   | 100.00 |
| app/api/v1/endpoints/api_projects.py     | 53.38  |
| app/api/v1/endpoints/api_registry.py     | 100.00 |
| app/api/v1/endpoints/api_system.py       | 100.00 |
| app/api/v1/endpoints/__init__.py         | 100.00 |

 
### Backend core (logic, import, filesystem)

| Module                                   | Score  |
|------------------------------------------|-------:|
| app/core/app_setup.py                    | 71.58  |
| app/core/constants.py                    | 60.43  |
| app/core/docx_import.py                  | 38.61  |
| app/core/project_file_system.py          | 80.61  |
| app/core/project_manager.py              | 43.74  |
| app/core/registry_manager.py             | 65.06  |
| app/core/__init__.py                     | 100.00 |

 
### Models (domain models)

| Module                                   | Score  |
|------------------------------------------|-------:|
| app/models/chapters_registry.py          | 100.00 |
| app/models/chapter_metadata.py           | 100.00 |
| app/models/chapter_save_request.py       | 100.00 |
| app/models/chapter_stats.py              | 100.00 |
| app/models/env_metadata.py               | 100.00 |
| app/models/project_metadata.py           | 83.53  |
| app/models/registry.py                   | 100.00 |
| app/models/requests.py                   | 100.00 |
| app/models/save_sheet_request.py         | 100.00 |
| app/models/sheets_list.py                | 100.00 |
| app/models/tiptap.py                     | 100.00 |
| app/models/__init__.py                   | 100.00 |

 
### Tests

| Module                                   | Score  |
|------------------------------------------|-------:|
| app/tests/test_api.py                    | 61.51  |
| app/tests/test_atomic_file_io.py         | 75.41  |
| app/tests/test_docx_import.py            | 78.02  |
| app/tests/test_project_manager.py        | 90.96  |
| app/tests/test_reg_manager.py            | 70.06  |
| app/tests/test_setup.py                  | 91.92  |
| app/tests/__init__.py                    | 100.00 |

 
### Utils and entrypoint

| Module                                   | Score  |
|------------------------------------------|-------:|
| app/utils/docx_preprocessing.py          | 91.48  |
| app/utils/file_io.py                     | 59.92  |
| app/utils/__init__.py                    | 100.00 |
| main.py                                  | 88.04  |

 
***

## Post‑refactoring – per‑module details

### Backend API and router

| Module                                   | Score  |
|------------------------------------------|-------:|
| app/__init__.py                          | 100.00 |
| app/api/api_router.py                    | 100.00 |
| app/api/__init__.py                      | 100.00 |
| app/api/v1/__init__.py                   | 100.00 |
| app/api/v1/endpoints/chapters.py         | 100.00 |
| app/api/v1/endpoints/project.py          | 100.00 |
| app/api/v1/endpoints/sheets.py           | 100.00 |
| app/api/v1/endpoints/system.py           | 84.00  |
| app/api/v1/endpoints/__init__.py         | 100.00 |

 
### Backend core (logic, import, filesystem, manager)

| Module                                   | Score  |
|------------------------------------------|-------:|
| app/core/app_setup.py                    | 69.26  |
| app/core/constants.py                    | 60.19  |
| app/core/docx_import_new.py              | 48.32  |
| app/core/exceptions.py                   | 100.00 |
| app/core/logger_config.py                | 80.84  |
| app/core/project_file_system_new.py      | 51.57  |
| app/core/project_manager_new.py          | 45.08  |
| app/core/scribe_manager.py               | 100.00 |
| app/core/__init__.py                     | 100.00 |

 
### Models (domain models)

| Module                                   | Score  |
|------------------------------------------|-------:|
| app/models/chapters_registry.py          | 100.00 |
| app/models/chapter_metadata.py           | 100.00 |
| app/models/enums.py                      | 100.00 |
| app/models/env_metadata.py               | 100.00 |
| app/models/path_resolver_response.py     | 100.00 |
| app/models/project_metadata.py           | 100.00 |
| app/models/registry.py                   | 100.00 |
| app/models/request_response.py           | 100.00 |
| app/models/SheetsRegistry.py             | 100.00 |
| app/models/tiptap.py                     | 100.00 |
| app/models/__init__.py                   | 100.00 |

 
### Tests

| Module                                           | Score  |
|--------------------------------------------------|-------:|
| app/tests/test_api.py                            | 38.54  |
| app/tests/test_api_injection_from_file.py        | 67.12  |
| app/tests/test_new_import.py                     | 57.15  |
| app/tests/test_new_manager.py                    | 58.48  |
| app/tests/test_ollama.py                         | 82.84  |
| app/tests/__init__.py                            | 100.00 |

 
### Utils and entrypoint

| Module                                   | Score  |
|------------------------------------------|-------:|
| app/utils/docx_preprocessing.py          | 86.23  |
| app/utils/master_reg_helper.py           | 78.50  |
| app/utils/path_resolver.py               | 59.05  |
| app/utils/storage.py                     | 43.52  |
| app/utils/__init__.py                    | 100.00 |
| main.py                                  | 85.46  |

 
***

## Warning and main issues (post‑refactoring)

### Types of issues still present

- Overly generic exceptions: several places still catch `Exception` instead of specific exception types (`W0718 broad-exception-caught`), for example in `system.py`, `app_setup.py`, `project_file_system_new.py`, `project_manager_new.py`, `storage.py`, etc. - Non‑optimal logging: use of direct f‑strings in logging calls (`logging-fstring-interpolation`), where lazy `%s` formatting would be preferable. - Control‑flow structure: `no-else-return`, `no-else-raise`, `inconsistent-return-statements` in some functions in `constants.py`, `storage.py`, `project_manager_new.py`. - Unused imports and symbols: several `unused-import` warnings in modules like `docx_import_new.py`, `chapter_metadata.py`, `env_metadata.py`, `registry.py`, `request_response.py`. - Naming and style: some names are not snake_case (`metadataFileName`, `SheetsRegistry.py`) and there are a few standalone strings (`pointless-string-statement`). - Architecture: a few cyclic imports involving `main.py`, `project_file_system_new`, `storage`, `request_response`, `path_resolver`. 
High scores do not mean the absence of problems: Pylint still highlights warnings on generic exceptions, logging, style and some cyclic imports; I treat them as an explicit to‑improve list for the next refactoring iterations. 
***

## Pylint – per‑category summary

### Prototype – average per category

| Category      | Included modules (examples)                 | Avg. score |
|---------------|---------------------------------------------|-----------:|
| Backend core  | app/core/*                                  | ~60–65     |
| API and router| app/api/*, app/api/v1/endpoints/*           | ~85–90     |
| Models        | app/models/*                                | ~98–100    |
| Utils         | app/utils/*                                 | ~80–85     |
| Tests         | app/tests/*                                 | ~78–80     |
| Entrypoint    | main.py                                     | 88.04      |

 
### Post‑refactoring – average per category

| Category      | Included modules (examples)                 | Avg. score |
|---------------|---------------------------------------------|-----------:|
| Backend core  | app/core/*                                  | ~70–75     |
| API and router| app/api/*, app/api/v1/endpoints/*           | ~96–100    |
| Models        | app/models/*                                | 100        |
| Utils         | app/utils/*                                 | ~75–80     |
| Tests         | app/tests/*                                 | ~60–65     |
| Entrypoint    | main.py                                     | 85.46      |

 