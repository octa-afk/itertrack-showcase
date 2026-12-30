# IterTrack

[Español](README.md) · **English**

**Real-time truck tracking on a map.**

A fleet was getting its alerts by email, and they were getting lost. IterTrack brings all its trucks together on a single screen. It has already been tested with a GPS device in a real vehicle.

https://github.com/user-attachments/assets/2c15efc1-7f40-454b-907b-e368764bcc0e

![Routes](media/captura-2-rutas.png)
![Reports](media/captura-3-reportes.png)

## AI assistant (MCP, read-only)

An AI assistant queries the demo data through MCP. IterTrack is read-only: in the last screenshot, the Google Calendar connector schedules the reviews.

![Live fleet](media/captura-mcp-1.png)
![Fleet dashboard](media/captura-mcp-2.png)
![Kilometers per day](media/captura-mcp-3.png)
![Reviews scheduled in Google Calendar](media/captura-mcp-4.png)

---

## For technical readers

```mermaid
flowchart LR
    GPS["Teltonika GPS"] -->|TCP| GW["Gateway"]
    GW --> DB[("PostgreSQL")]
    API["FastAPI API"] --> DB
    WEB["React web app"] -->|HTTPS + JWT| API
    IA["AI assistant"] -->|MCP, read-only| API
```

**Stack:** Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, React, TypeScript, Docker Compose, GitHub Actions and Azure.

### Three decisions

**1. Keeping each company's data separate**
- *Problem:* several organizations share the platform.
- *Solution:* the organization comes from the authenticated user; the client never chooses it.
- *Why:* requesting another organization's resource returns `404` instead of `403`, so its existence is not revealed.

```python
def test_org_admin_cannot_read_another_organization_invitation(
    client_as, db_session, test_org, test_org2
):
    admin = make_user(db_session, test_org, "orgadmin2", "org_admin")

    with client_as(admin) as client:
        response = client.get(f"/organizations/{test_org2.id}/invitation")

    assert response.status_code == 404
```

**2. Letting AI query without modifying**
- *Problem:* an AI assistant accesses a company's data.
- *Solution:* the MCP tools are read-only and query the platform's own API using only `GET`.
- *Why:* they inherit the isolation between organizations and cannot create or delete anything.

**3. Not losing GPS positions**
- *Problem:* if the database fails, a point already acknowledged to the device is lost.
- *Solution:* the gateway acknowledges data only after saving it.
- *Why:* without an acknowledgment, the device sends it again. Rejected points are recorded as alerts.

The full code is available to show in an interview.
