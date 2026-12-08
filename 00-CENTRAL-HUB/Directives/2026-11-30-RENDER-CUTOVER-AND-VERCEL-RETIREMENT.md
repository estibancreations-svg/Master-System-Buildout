# Render cutover and Vercel retirement

**Authority:** Estiban Creations, November 30, 2026, in the conversation about redirecting all formerly Vercel-hosted systems to Render.

**Vercel retirement date: January 1, 2027.** Move all active workloads and dependencies formerly pointed at Vercel before that date. Use Render for replacement hosting. Preserve the approved application layout, route behavior, authorization, data access and workflow semantics. Existing application data and authentication bindings must be verified for each workload.

For each project, record the source repository and tested commit, Render service, canonical URL, domains and callback changes, acceptance evidence and the rollback deployment. Replace Vercel-linked required checks only after equivalent Render evidence is available. Retire obsolete links and deployment hooks after callers are accounted for. Record legacy repository and alias disposition in the cutover tracker.

[Render Cutover and Vercel Decommissioning](https://chatgpt.com/space/page_e91dca1c6bd48191b04066ead7d1d750)
