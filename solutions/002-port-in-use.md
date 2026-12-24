# Challenge 2 — Port already in use! Who is using it?

**Topic:** Linux

## Answer

```bash
lsof -i :8080     # shows the PID using port 8080
ss -tlnp          # also works, shows listening ports + process
kill <PID>        # only if it is safe to stop that process
```

## Lesson

Find first, kill second. Never kill blind — that process might be your production app.

📱 Daily challenge: [@deploy.and.grow](https://www.instagram.com/deploy.and.grow/)
