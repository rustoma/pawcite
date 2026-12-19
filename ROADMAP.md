# Roadmap

Tick a ticket when its pull request is merged. Later milestones list planned tickets; their
detailed files are written when you reach them.

## APP-M0 · Setup
- [ ] APP-001 Create the repository on GitHub
- [ ] APP-002 Connect your AI assistant to this repo
- [ ] APP-003 Install uv and Python 3.14
- [ ] APP-004 Create issues and add them to the board

## APP-M1 · Python basics
- [ ] APP-005 Values, functions, collections *(hands-on)*
- [ ] APP-006 Classes, errors, modules *(hands-on)*
- [ ] APP-007 Type hints and async *(hands-on)*

## APP-M2 · Python project
- [ ] APP-008 Create the Python workspace
- [ ] APP-009 Ruff, mypy and pytest
- [ ] APP-010 Run checks before every commit
- [ ] APP-011 CI for Python
- [ ] APP-012 PostgreSQL with pgvector in docker compose

## APP-M3 · First API
- [ ] APP-013 Hello FastAPI
- [ ] APP-014 Request and response models
- [ ] APP-015 Test the API
- [ ] APP-016 Settings and secrets
- [ ] APP-017 Your first LLM call through the gateway
- [ ] APP-018 Answer questions with the LLM (no papers yet)

## APP-M4 · First mobile app
- [ ] APP-019 Create the Expo app and open it on your phone
- [ ] APP-020 Tour the project and reset it
- [ ] APP-021 The Ask screen *(hands-on)*
- [ ] APP-022 About and safety screen
- [ ] APP-023 Type checks, lint and CI for the app
- [ ] APP-024 Connect the app to your API
- [ ] APP-025 A typed API client from OpenAPI
- [ ] APP-026 Milestone demo: ask from your phone

## APP-M5 · Answers you can see
- [ ] APP-027 Answer blocks: the contract
- [ ] APP-028 The model answers in blocks
- [ ] APP-029 Can my dog eat it? A food list from veterinary sources
- [ ] APP-030 /ask checks the food list first
- [ ] APP-043 Stay on topic: a question sorter *(added later, done after APP-030)*
- [ ] APP-031 Draw the blocks in the app *(hands-on)*
- [ ] APP-032 Animate the verdict card
- [ ] APP-033 Blocks appear one by one
- [ ] APP-034 Haptics and a loading mascot
- [ ] APP-035 Stream blocks as they are ready
- [ ] APP-036 Polish or English
- [ ] APP-037 Milestone demo: answers you can see

## APP-M6 · Sources and evidence cards
- [ ] APP-038 Write the sources policy
- [ ] APP-039 The EvidenceCard model
- [ ] APP-040 Evidence cards as files
- [ ] APP-041 Keep paid papers out of the repo
- [ ] APP-042 Write your first evidence cards *(hands-on)*

---

## Planned (tickets written later)

### APP-M7 · Papers in
Search Europe PMC · store paper metadata (SQLAlchemy and Alembic) · download open-access full
text and record licences, following `docs/sources-policy.md` · parse the XML into sections ·
chunk sections · embeddings through the gateway · load evidence cards into the database and embed
them · an ingestion worker (Procrastinate)

### APP-M8 · Answers with citations
Polish questions, English papers: translate the question for search or use a multilingual
embedding model (compare both) · vector search · full-text search · hybrid search · prompts with
sources (open-access chunks and evidence cards) · a sources block in answers · tap a citation to
open the paper · paid papers shown as a PawCite summary and a link, never their text · citations
streamed with the blocks

### APP-M9 · Polish dog law
Acts from the Sejm ELI API, stored in full (official documents are not protected, art. 4) ·
chunk by article, paragraph and point · answers that cite "art. X ust. Y" and link the act ·
chipping and registration (KROPiK) · the ban on keeping dogs on chains (from July 2027) · local
dog fees and municipal rules · a law-card answer block · a digest when an act changes

### APP-M10 · Found a dog? Shelters near you
Every gmina adopts a programme for homeless animals each year by 31 March, naming its shelter
and a 24-hour vet for road accidents: collect them from the voivodeship official journals ·
extract the shelter, the vet and the catching service with structured outputs, and review them ·
find the user's gmina from their location (official boundaries) · a map of shelters · a "found a
dog" guide: stay safe, check for a tag, have the chip read (vet, shelter, city guard), who to call
in this gmina · a "lost my dog" checklist · dogs for adoption: link to each shelter's own page;
listings and photos only from shelters that agree to it · refresh every spring

### APP-M11 · Paper cards and evidence badges
Fill evidence cards automatically for open-access papers (the same model as APP-039) · batch
processing · you review generated cards like hand-written ones · an animated evidence-meter block ·
more block types (compare two methods, checklist)

### APP-M12 · Evals in Python
Golden set of Polish questions · retrieval metrics · LLM judges (faithfulness, overstating
evidence, block choice) · human labels (optional FastAPI labeling tool) · calibration · CI gate

### APP-M13 · Accounts and limits
Better Auth service with email codes · the app signs in · FastAPI verifies tokens · daily
question limits · account deletion

### APP-M14 · Research agent and digests
LangGraph agent with Postgres checkpointing · weekly digest per topic · push notifications ·
deep-research mode with approval

### APP-M15 · Observability and deployment
OpenTelemetry traces from the app through the gateway · Terraform using the gateway's module ·
deploy-and-destroy on AWS (EU region)

### APP-M16 · Safety and red-teaming
Safety test suite (no doses, no diagnosis, emergencies to a vet; toxic foods always open with a
vet alert) · prompt-injection tests with planted papers · CI gate

### APP-M17 · Distillation
Training data from the paper-card extractor · LoRA fine-tuning on a rented GPU · served behind
the gateway · evaluated against the large model
