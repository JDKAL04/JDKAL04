# Jaideep Kalluri

Computer Science and Engineering graduate (Shiv Nadar University, 2026; Minor in Economics) working in reinforcement learning, applied machine learning and full-stack development. Every project below is open source under the MIT licence, has its own README and tests, and the ones with a link run in the browser right now.

## Research

- **Optimizing Packet Delivery Ratio for Mission-Critical Applications in Non-Terrestrial Network Using Reinforcement Learning.** Accepted at the 41st International Conference on Information Networking (ICOIN 2027), IEEE. Models packet delivery for UAV swarms in post-disaster networks as a Markov Decision Process and compares six tabular reinforcement learning methods in NVIDIA Sionna simulations.
- **Street-level greenery in 48 Indian cities** (in preparation). Measures greenery from 96,000 Google Street View images and compares it with satellite vegetation and citizens' satisfaction in the national Ease of Living survey, after benchmarking 14 segmentation models.
- **Teaching Assistant, Reinforcement Learning**, Shiv Nadar University (Spring 2026): led and graded the course's laboratory sessions.

## Projects

### [Takeback](https://github.com/JDKAL04/takeback) · [play it](https://takeback-chess.vercel.app)
Chess platform built on an engine written from scratch: iterative-deepening alpha-beta search with a transposition table, late-move reductions and quiescence search over perft-verified move generation. Includes a 50-level campaign with bosses and upgrades, full games at five rated strengths, 480 rated puzzles and opening lessons.
<br>TypeScript · React · Web Workers · Supabase · Vercel

### [Hearsay](https://github.com/JDKAL04/hearsay) · [try it](https://hearsay-steam.vercel.app)
Recommends Steam games by running Personalized PageRank over a player's friend network, with an interactive network view and a documented methodology and offline evaluation. No lookup is stored or logged.
<br>Python · FastAPI · React · network analysis

### [Dewey](https://github.com/JDKAL04/dewey)
Local app that sorts a Spotify library into playlists. A tiered tagging pipeline (a self-built index of 2.6 million Discogs master releases, iTunes, Wikidata and CLAP audio embeddings, with Gemini only for leftovers) feeds natural-language playlist search, clustering, discovery and safe duplicate removal.
<br>Python · FastAPI · React · PyTorch · SQLite

### [Repo Doctor](https://github.com/JDKAL04/repo-doctor) · [try it](https://my-repo-reviewer.vercel.app)
Checks a public GitHub repository's README, structure and code, naming the exact line behind every finding. A second model can reject a reported issue only by quoting the line that prevents it, and code verifies that quote, so made-up findings never reach the screen.
<br>Python · FastAPI · Google ADK · Gemini · retrieval (RAG)

### [Knack](https://github.com/JDKAL04/knack) · [try it](https://myknack.vercel.app)
Behavioural-finance analytics for Indian bank statements and stock tradebooks: lifestyle inflation, forgotten subscriptions, the disposition effect, trading costs and panic selling. Everything runs in the browser, no file leaves the device, and it describes habits without giving advice.
<br>TypeScript · Next.js · PDF and spreadsheet parsing

### [Nivas](https://github.com/JDKAL04/nivas)
Student hostel management system for six roles: rooms, admissions, monthly bills, payments, mess charges, complaints, grants and staff payroll. Past bills never change, the last bed can't be given out twice, and every page's access rule is tested.
<br>Python · Django · PostgreSQL · Docker

## Tools I work with

Python, TypeScript, PyTorch, Hugging Face, scikit-learn, React, Next.js, FastAPI, Django, PostgreSQL, Supabase, Docker, Vercel, GitHub Actions, Google Earth Engine, NVIDIA Sionna, and Google's Agent Development Kit with Gemini.
