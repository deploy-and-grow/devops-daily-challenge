# Challenge 1 — 3 waiters → 10 waiters, food still LATE. Why?

**Topic:** Kubernetes scaling

## Answer

More waiters, same kitchen. Scaling pods only helps if pods are the bottleneck.

Common real causes:
- **Database bottleneck** — all pods wait on one slow DB
- **Pod not ready** — readiness probe failing, low CPU/memory limits
- **One slow API / lock** shared by everyone

## Lesson

Only increasing replicas is not the solution. First find the bottleneck: DB, CPU, API, or lock — then scale that.

📱 Daily challenge: [@deploy.and.grow](https://www.instagram.com/deploy.and.grow/)
