<div align="center">

# Malik Abu Hammad

**.NET Backend Engineer** — Amman, Jordan

*I make legacy systems fast and new systems last.*

`C#` · `SQL` · `Clean Architecture` · `Angular`

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/malik-abuhammad)
[![Email](https://img.shields.io/badge/Email-Say%20hello-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:malik.shaher16@gmail.com)

</div>

<br>

## About

I build and rescue backend systems on the .NET stack — the kind that handle real traffic, real money, and real deadlines. Most of my work lives in two worlds: **designing new platforms** with lean, clean architecture, and **untangling existing ones** — the stored procedure that takes 40 seconds, the API that returns 503 under load, the schema nobody dares to touch.

I care about code that reads like it was written by someone who will have to debug it at 2 AM. Because usually, that someone is me.

```csharp
public sealed class MalikAbuHammad : IBackendEngineer
{
    public string Approach =>
        "Start minimal. Measure before optimizing. " +
        "Architecture should earn its complexity.";

    public IEnumerable<string> StrongestAt() =>
        new[]
        {
            "Clean Architecture without the ceremony",
            "SQL performance surgery (T-SQL & PostgreSQL)",
            "Payment flows, concurrency & the outbox pattern",
            "APIs that survive contact with production"
        };

    public void EveryDay() { Design(); Ship(); Refactor(); Coffee(); }
}
```

<br>

## Now

- 💳 **Building** a payments portal — HyperPay checkout + automated course enrollment, Angular front, .NET back, outbox-driven fulfillment
- 🏫 **Optimizing** large-scale school management platforms — query plans, approval workflows, API layers serving thousands of daily users
- 🏨 **Designing** a B2B hotel booking engine — supplier abstraction, wallet concurrency with row-level locking, markup pipelines
- 📐 **Growing toward** technical leadership — architecture reviews, splitting work across teams, mentoring

<br>

## Stack

| | |
|:--|:--|
| **Languages** | ![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=sharp&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/T--SQL%20%2F%20PL%2FpgSQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| **Backend** | ![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat-square&logo=dotnet&logoColor=white) ![EF Core](https://img.shields.io/badge/EF%20Core-6C3483?style=flat-square&logo=dotnet&logoColor=white) ![SignalR](https://img.shields.io/badge/SignalR-2C7EBB?style=flat-square&logo=dotnet&logoColor=white) |
| **Frontend** | ![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white) |
| **Databases** | ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white) |
| **Tooling** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05033?style=flat-square&logo=git&logoColor=white) ![IIS](https://img.shields.io/badge/IIS-5E5E5E?style=flat-square&logo=windows&logoColor=white) ![Visual Studio](https://img.shields.io/badge/Visual%20Studio-5C2D91?style=flat-square&logo=visualstudio&logoColor=white) |

<details>
<summary><b>Architecture toolkit</b> — patterns I actually use in production</summary>
<br>

| Pattern | Where it earns its keep |
|:--|:--|
| **Clean Architecture** | Lean three-project structure (Api / Core / Infrastructure) — no ceremonial layers |
| **Outbox pattern** | Reliable side effects after payment: enroll, notify, retry — without a message broker when the DB can do the job |
| **Repository + DI** | Testable data access, swappable suppliers behind one interface |
| **Row-level locking** | `SELECT ... FOR UPDATE` for wallet balances — TOCTOU races don't get a second chance |
| **CQRS (pragmatic)** | Only where read and write models genuinely diverge |
| **SOLID** | As a code-review lens, not a religion |

</details>

<br>

## Field notes

Things I've shipped or fixed that I'm quietly proud of:

- 🔧 Took a stored procedure from a **274,000-row cardinality misestimate** (nested-loop fan-out, correlated subqueries firing 100K+ times) down to milliseconds with `OUTER APPLY` and indexed temp tables
- 🧵 Eliminated a wallet double-spend race condition with PostgreSQL row-level locking in EF Core
- 📦 Migrated 5,400+ records across databases in one set-based `MERGE ... OUTPUT` pass — no cursors were harmed
- 📄 Wrote API documentation that an external vendor integrated against without a single clarification call

<br>

## GitHub

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=malikabuhammad&show_icons=true&hide_border=true&hide_title=true&theme=default&include_all_commits=true" alt="GitHub stats" height="160">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=malikabuhammad&layout=compact&hide_border=true&theme=default&langs_count=6" alt="Top languages" height="160">

</div>

<br>

## Connect

<div align="center">

**Open to** — architecture discussions · backend collaborations · hard performance problems

[![LinkedIn](https://img.shields.io/badge/LinkedIn-malik--abuhammad-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/malik-abuhammad)
[![Email](https://img.shields.io/badge/Email-malik.shaher16%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:malik.shaher16@gmail.com)

<br>

*على قَدْرِ أهلِ العزمِ تأتي العزائمُ*

<sub>"Resolve arrives in the measure of those who resolve." — Al-Mutanabbi</sub>

<br>
<sub>P.S. You look good today, my friend. 😄</sub>

</div>
