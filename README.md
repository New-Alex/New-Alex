# Alexander Domnichev

**Automation & AI developer for business teams: Python, TypeScript, API integrations and LLM agents.** I build bots, data pipelines and AI assistants that take hours of manual work off a team. Twenty years running sales, procurement, hiring and finance (regional sales director, team of 100) mean I start from your process and your numbers.

**See my work:** [four case studies with live demos and short videos](https://new-alex.github.io/work/): a car import calculator, a Telegram order bot, a listing monitor and AI answers with source checks.

**Open source:** [AD Build Log](https://github.com/New-Alex/ad-build-log), a review panel for AI coding agents (MIT, automated tests in CI on Windows, macOS and Linux). A task closes only when each criterion has a test that fails without the fix and a person signs off.

Telegram bots for 16 clients, OpenAI and Anthropic integrations, a private monitor over about 200 job and tender sources that saves 2 to 3 hours of search a day, and full-cycle web apps built as a two-developer team.

Remote · GMT+3 · Russian native, English and German written
Client names are confidential; selected code and architecture walkthroughs on request.
📫 domnichevalexander@gmail.com · [Case studies](https://new-alex.github.io/work/) · [Demo websites](https://new-alex.github.io/website-demos/) · [LinkedIn](https://www.linkedin.com/in/alexander-domnichev) · [Telegram Build Log](https://t.me/domnichev_build)

---

## What I do

- **AI automation**: OpenAI & Anthropic Claude APIs, document Q&A with RAG (ChromaDB, FAISS), AI agents, automated reports
- **Telegram**: bots and Mini Apps (aiogram, python-telegram-bot): forms, lead capture, AI dialogs, Google Sheets & DB integration
- **Web**: React / TypeScript front-ends, Node.js / Express back-ends, REST APIs, SQLite
- **Data**: web scraping incl. dynamic pages (Selenium), CSV/Excel/JSON, CRM integrations, automated tests
- **Game dev**: Unity 6.3 (C#), game design, Blender for 3D assets
- **Applied cryptography & high-performance computing**: digital-signature analysis (ECDSA / Schnorr), number theory and lattice-reduction algorithms, compute-heavy pipelines over tens of millions of records in Python, Rust and C++
- **Infrastructure**: Linux VPS, Docker, Nginx, HTTPS, background services, backups

**Stack:** Python · JavaScript / TypeScript · C# · SQL · Bash · React · Node.js / Express · aiogram · Selenium · OpenAI / Anthropic / Gemini APIs · RAG · Unity · Blender · Docker · Nginx · Linux · Git

---

## Selected work

### AD Build Log: review panel for AI coding agents (Python, open source)
[github.com/New-Alex/ad-build-log](https://github.com/New-Alex/ad-build-log) · MIT. A task closes only when every acceptance criterion is backed by a test that fails without the fix, and a person signs off. Agents connect over MCP but cannot accept their own work. Automated tests run in CI on Windows, macOS and Linux.

### Order & job monitoring system (Python)
Tracks ~200 sources with rate-limited collectors, a scheduler, SQLite storage, LLM-assisted review of every finding, and **1,200+ automated tests**. My own product; the code is private, happy to walk through the approach.

```python
# A route is read only when it is enabled — checked again even
# after a between-request pause, so a disabled source never leaks into a run.
def route_allowed(conn, route_id):
    if requires_explicit_enable(route_id) and not route_is_enabled(conn, route_id):
        return False, f"route {route_id} is disabled"
    ...
```

### El Pockets, political-economy management sim *(in development)*
A city-state dictator simulator built in **Unity** (C#): run the economy, politics and population of an island while staying in power. ~65 commits and a deep web of interlocking systems, construction and economy, six-good trade with sanctions and bypasses, a bank with loans, IMF programs and elite deposits, migration with social classes, factions, parties and elections, tourism and policing, propaganda and media, war, and **146 scripted event assets** with branching choices and delayed consequences. Clean architecture: dependency injection (VContainer), ScriptableObjects for data, systems behind interfaces, full save/load with autosave. 2D art pipeline: models built in **Blender** and rendered to sprites. Grew out of an earlier **React / TypeScript** web prototype (Express, SQLite, Google Gemini API).

```csharp
public class EconomyService : IEconomyService
{
    private readonly GameResourcesSO _resources;

    [Inject]
    public EconomyService(GameResourcesSO resources) => _resources = resources;

    public bool Embezzle(int amount)
    {
        if (_resources.Treasury < amount) return false;
        _resources.AddTreasury(-amount);
        _resources.AddPersonalAccount(amount);
        _resources.ModifyHappiness(-5);   // penalty for stealing
        return true;
    }
}
```

### SashaGame, portfolio & testing platform (TypeScript)
Full-stack: React + Tailwind front-end, **Express + SQLite** back-end, admin panel, REST API, robots & sitemap.

```ts
app.get("/api/games", (req, res) => {
  const games = db.prepare("SELECT * FROM games ORDER BY created_at DESC").all();
  res.json(games);
});
```

### Telegram bots & automation (Python)
Business bots for clients: menus, forms, order flows, AI dialogs, Google Sheets and database integration, deployed on a Linux VPS. Client code stays with the clients.

**Now in development, a companion bot for the order monitoring system** (aiogram 3). It sends the owner the latest lists of orders and vacancies, splits long lists into Telegram-sized messages without cutting an item in half, and answers only the owner's chat: it never writes to anyone else.

```python
router = Router()
router.message.filter(F.chat.id == OWNER_CHAT_ID)  # everyone else is ignored

def chunks(text: str, size: int = 3500):
    """Split on line breaks so a list item is never cut in half."""
    part = ""
    for line in text.splitlines(keepends=True):
        if len(part) + len(line) > size and part:
            yield part
            part = ""
        part += line
    if part:
        yield part

@router.message(Command("orders"))
async def orders(message: Message) -> None:
    await send_list(message, "orders", "Orders")
```

### csvcount, small, clean CLI (Python, stdlib only)
Counts CSV data rows (quoted newlines handled), with unit tests and documented exit codes, an example of how I keep even small tools tidy and tested.

### Team projects, full-cycle web delivery
Projects built as a two-developer team (client work, shown with permission; client names omitted):

- **Catalog website for a SIP-house builder**: Next.js front end with SEO (sitemap, robots, analytics), FastAPI + PostgreSQL API for house projects and a blog, React admin panel with image upload, reordering and Telegram login; Docker, Nginx, HTTPS, automated deploy via GitHub Actions, pytest.
- **Members' web app for a community club**: Telegram login with JWT and token refresh, an SOS button that posts incident alerts to the club's Telegram group topic, events and partner-offer pages; FastAPI, PostgreSQL, Alembic, React/Vite, Redux Toolkit, CI/CD.
- **Restaurant menu app + admin panel**: categories and dishes management, Firebase auth; React, TypeScript, Redux.
- **Product-catalog website for a grain and legume producer**: catalog, slider, interactive map, animations; React, Tailwind.

**Team stack:** FastAPI · PostgreSQL · SQLAlchemy / Alembic · Next.js · React · Redux Toolkit · Docker · Nginx · GitHub Actions

---

## How I work
Written requirements and acceptance criteria first, small verified steps, tests before delivery, clear written reports. I use Claude Code and Codex daily, reviewing every change before commit. Client work is under confidentiality, so most code is private, happy to walk through the approach.

Send me the process that eats your team's hours, and I'll reply with a plan and an estimate.
