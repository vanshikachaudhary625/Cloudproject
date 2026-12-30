# CloudWise — Cloud Service Model & Cost Advisor

**Vanshika Chaudhary** · ABES Engineering College · Problem 2 — CloudWise

CloudWise helps startups choose a cloud service and deployment model, compare monthly costs and simulate elastic scaling.

## System parameters
Defined centrally in `server/index.js`: 70% target utilization, minimum 1 instance, 1-hour scale-up delay, 30-day month (720 hours). ABES fictional rates: Small ₹4/hour (100 req/s), Medium ₹8/hour (200 req/s), Large ₹16/hour (400 req/s), reserved 40% discount, PaaS ₹6/hour (150 req/s), SaaS ₹150/user/month, storage ₹2/GB-month, transfer ₹5/GB, on-premise ₹240,000/36 months + ₹3,000/month.

## Architecture
React + Vite frontend; Node.js + Express REST API; Neon Postgres for persistent scenarios. Browser → API estimate engine; API → Neon for saved scenarios. No object storage required.

## Run locally
Node.js 18+ required.

```bash
npm install
cp .env.example .env
npm run dev
```
Frontend: http://localhost:5173 · API: http://localhost:4000

## API
- `GET /health` — health JSON
- `GET /api/config` — rate card and system parameters
- `POST /api/estimate` — full estimate and recommendation (requires users, storage, egress, booleans os/campus and 24-value traffic array)
- `GET /api/scenarios`, `POST /api/scenarios` — saved scenarios (Neon required)
- `GET /scenario/:id` — retrieve shareable scenario (Neon required)

## Zero-cost deployment
Use only approved free tiers (Vercel/Netlify, Render or approved serverless, Neon). Do not enter a payment card or start a paid plan. The ABES prices are fictional simulation values, not real cloud charges. Verify current free-tier limits before deployment.

## Scaling to 800 users
The frontend is static/CDN-served; the API is stateless and stores scenarios in Postgres. Database connection/query limits or a single free backend instance may constrain 800 concurrent users first. Use serverless autoscaling, connection pooling, caching, indexes and load tests; free tiers may throttle or sleep.

## Important links
- GitHub: https://github.com/vanshikachaudhary625/Cloudproject
- Live demo and deployed `/health`: add after deployment
- Demo video: add unlisted video URL

## Declaration
AI assistance was used during development. Review, test and understand every file before submission, and accurately declare tools used. You must be able to explain the implementation and make a live change during the viva.
