# Ayoub Laaoufi

### Backend & DevOps Engineer

Software Engineering student at 1337 Coding School (42 Network | UM6P), Morocco

I build backend systems and the infrastructure they run on: APIs, databases, containers, and pipelines. I'd rather know *why* something works than just that it does.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Engineer:
    name: str
    role: str
    school: str
    country: str
    obsession: str


def main() -> None:
    me = Engineer(
        name="Ayoub Laaoufi",
        role="Backend & DevOps Engineer",
        school="1337 Coding School (42 Network | UM6P)",
        country="Morocco",
        obsession="building backends and the infrastructure they run on",
    )

    print(f"Hi, I'm {me.name}.")


if __name__ == "__main__":
    main()
```

---

## $ docker compose up stack

```yaml
services:
  languages:
    image: ayoub/languages:latest
    command: ["C", "C++", "Python", "JavaScript", "TypeScript", "SQL", "Bash"]

  backend:
    image: ayoub/backend:latest
    command: ["FastAPI", "Django", "Node.js", "REST APIs", "SQLAlchemy"]
    depends_on:
      - databases

  databases:
    image: ayoub/databases:latest
    command: ["PostgreSQL", "MariaDB"]

  infrastructure:
    image: ayoub/infrastructure:latest
    command:
      - Linux
      - Docker
      - Docker Compose
      - NGINX
      - CI/CD
      - Git

  systems:
    image: ayoub/systems:latest
    command:
      - TCP/IP
      - HTTP/1.1
      - Sockets
      - POSIX
      - Threads
      - poll()
    restart: unless-stopped
```
## My 42 stats
[![42 badge](https://flexinette.com/b/wmBJG05qSyuRFq)](https://profile.intra.42.fr/users/aylaaouf)
