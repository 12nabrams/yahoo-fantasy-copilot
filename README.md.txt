Yahoo Fantasy Co-pilot
A personal fantasy football assistant for a single Yahoo Fantasy league. It reads my own league's rosters, matchups, and scoring (read-only) to power start/sit and trade suggestions.


Fantasy data provided by Yahoo Fantasy. This project uses the Yahoo Fantasy Sports API and links back to Yahoo Fantasy per the API terms.


Status: In development. Single-user hobby project. Not a commercial product and not redistributed.


________________


What this is
I'm a solutions/software engineer, and every year I pick one hands-on project to keep my skills sharp. This year it's a fantasy football co-pilot for my own Yahoo league. It is deliberately small: one league, one user (me), read-only access. The point is to practice serverless Python, clean API ingestion, and lightweight predictive modeling against a real dataset I care about.


It is not a SaaS product, has no userbase, and does not resell or redistribute any Yahoo Fantasy data.
What it does
* Pulls my league's settings, rosters, free agents, and weekly matchups (read-only).
* Generates internal weekly projections and a value-over-replacement score per player.
* Suggests start/sit lineups based on matchup and game-environment factors.
* Evaluates trade offers by net roster value rather than gut feel.


All outputs are advisory and for my own use. The app never writes to my Yahoo league.
Architecture
Lightweight and serverless, optimized to run on free tiers.


Yahoo Fantasy API (OAuth 2.0, read-only)
        |
   Ingestion layer (httpx + Pydantic)
        |
   3-tier cache (token store, /tmp, free-tier KV)
        |
   FastAPI app  ->  serverless (AWS Lambda / Vercel)
        |
   Modeling + decision engine (Pandas)

Layer
	Choice
	Why
	Language
	Python 3.12
	Async API calls, Pandas for modeling
	Web
	FastAPI + Pydantic
	Strict schema validation of nested Yahoo payloads
	Auth
	OAuth 2.0 (Yahoo), read-only scope
	Required by the API; tokens stored in env/secrets, never committed
	Hosting
	AWS Lambda or Vercel Functions
	Free tier is ample for single-user load
	Cache
	In-process + /tmp + free-tier KV
	Minimizes API calls and respects rate limits
	Data use and compliance
This project is built to stay well inside Yahoo's API terms:


* Read-only. The app requests read-only scope and never modifies league data.
* Single league, single user. Scoped to my own Yahoo Fantasy league. Estimated users: fewer than 1,000 (realistically, one).
* Rate-limit friendly. Responses are cached with TTLs and player data is paginated and reused, so the app makes the minimum number of calls needed.
* No redistribution. Yahoo Fantasy data is used only inside this app for my own decisions. Nothing is resold, republished, or shared.
* Attribution. The app displays "Fantasy data provided by Yahoo Fantasy" with a link back to Yahoo Fantasy.
* Secrets. Consumer key and secret are read from environment variables or a gitignored secrets file. No credentials or tokens are committed to this repo.
Tech stack
Python · FastAPI · Pydantic · Pandas · httpx · OAuth 2.0 · AWS Lambda / Vercel
Roadmap
* Define data models and valuation logic
* Design serverless architecture and caching strategy
* Yahoo OAuth 2.0 handshake + token refresh
* Ingestion layer (rosters, matchups, free agents)
* Weekly projection + value-over-replacement engine
* Start/sit optimizer
* Trade analyzer
About
Built and maintained by Nicholas Abrams as a personal engineering project. Questions about API usage or compliance are welcome via the contact on file with the API application.