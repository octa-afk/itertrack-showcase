# IterTrack

**Español** · [English](README.en.md)

**Seguimiento de camiones en un mapa, en tiempo real.**

A una flota las alertas le llegaban por mail y se traspapelaban. IterTrack reúne sus camiones en una sola pantalla. Ya se probó con un equipo GPS en un vehículo real.

[![Demo de IterTrack](media/captura-1-panel.png)](media/itertrack-demo.mp4)

▶ [Ver el video (45 s)](media/itertrack-demo.mp4)

![Rutas](media/captura-2-rutas.png)
![Reportes](media/captura-3-reportes.png)

---

## Para perfiles técnicos

```mermaid
flowchart LR
    GPS["GPS Teltonika"] -->|TCP| GW["Gateway"]
    GW --> DB[("PostgreSQL")]
    API["API FastAPI"] --> DB
    WEB["Web React"] -->|HTTPS + JWT| API
    IA["Asistente de IA"] -->|MCP, solo lectura| API
```

**Stack:** Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic, React, TypeScript, Docker Compose, GitHub Actions y Azure.

### Tres decisiones

**1. Que una empresa no vea datos de otra**
- *Problema:* varias organizaciones comparten la plataforma.
- *Solución:* la organización sale del usuario autenticado, nunca la elige el cliente.
- *Por qué:* pedir un recurso ajeno responde `404` y no `403`, para no revelar que existe.

```python
def test_org_admin_cannot_read_another_organization_invitation(
    client_as, db_session, test_org, test_org2
):
    admin = make_user(db_session, test_org, "orgadmin2", "org_admin")

    with client_as(admin) as client:
        response = client.get(f"/organizations/{test_org2.id}/invitation")

    assert response.status_code == 404
```

**2. Que la IA pueda consultar sin modificar**
- *Problema:* un asistente de IA accede a datos de una empresa.
- *Solución:* las herramientas MCP son de solo lectura y consultan la propia API únicamente por `GET`.
- *Por qué:* así heredan el aislamiento por organización y no pueden crear ni borrar nada.

**3. No perder posiciones del GPS**
- *Problema:* si la base falla, un punto confirmado al equipo no vuelve.
- *Solución:* el gateway confirma la recepción recién después de guardar.
- *Por qué:* sin confirmación, el equipo reenvía. Los puntos rechazados quedan registrados como alertas.

El código completo está disponible para mostrar en una entrevista.
