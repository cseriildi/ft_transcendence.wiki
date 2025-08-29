'''mermaid
flowchart TB
 subgraph pubnet["Public"]
        gateway["Gateway - TLS termination"]
  end
 subgraph privnet[" "]
        fe["Frontend: TS+Tailwind"]
        api["API Core: Fastify/Node 20"]
        ds["Data Service: Fastify + SQLite single writer"]
        db[("SQLite file")]
        privLabel(["Private Docker network - internal"])
  end
    ds --- db
    user(["User Browser"]) -- HTTPS 443 (fallback 8443) --> gateway
    gateway -- / --> fe
    gateway -- /api/* --> api
    gateway -- /ws --> api
    api -- HTTP --> ds
    health["Each service: GET /healthz and GET /readyz"] --- gateway & api & ds
    fe --- health
