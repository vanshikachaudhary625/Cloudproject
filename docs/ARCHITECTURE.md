# CloudWise architecture

```mermaid
flowchart LR
  U[Student / Startup user] --> F[React + Vite dashboard]
  F --> A[Express REST API]
  A --> E[Recommendation and estimate engine]
  A --> D[(Neon Postgres)]
  E --> F
```

- Frontend: React, Vite, Recharts and Lucide icons. Static UI can be deployed on Vercel or Netlify free tier.
- Backend: Node.js and Express REST API. Use an approved free backend/serverless option.
- Database: Neon Postgres serverless driver for saved scenarios.
- The estimate engine is deterministic and stateless. Persisted scenarios live in the database rather than server memory.
- No object storage is required by the current feature set.
