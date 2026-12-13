<a href="https://vikassh.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png">
    <img src="./assets/banner-light.png" width="100%" alt="Vikas Kukreti — Software Engineer. Distributed systems, web, and mobile.">
  </picture>
</a>

<p align="center">
  <a href="https://vikassh.com/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/website-dark.png"><img height="36" src="./assets/website-light.png" alt="Website"></picture></a>
  <a href="https://www.linkedin.com/in/vikas-kukreti"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/linkedin-dark.png"><img height="36" src="./assets/linkedin-light.png" alt="LinkedIn"></picture></a>
  <a href="https://vikassh.com/resume"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/resume-dark.png"><img height="36" src="./assets/resume-light.png" alt="Résumé"></picture></a>
  <a href="https://vikassh.com/#projects"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/projects-dark.png"><img height="36" src="./assets/projects-light.png" alt="Projects"></picture></a>
</p>

## <img src="./assets/slash.png" width="20" alt=""> About

Over the past 4.5+ years, I've designed and scaled distributed backend systems alongside web and mobile apps used by millions. It all started in 7th grade out of pure curiosity when I reverse-engineered a mobile game just to see how it worked, and I still love digging under the hood today.

I'm currently an **SDE II at [Wishlink](https://vikassh.com/#wishlink)** and previously held the same role at **[ByteLearn](https://vikassh.com/#bytelearn)**. Most of my work combines product and systems thinking across high-throughput backend services, async data pipelines, B2B/B2C products, and internal data platforms. Once things are live, I spend time measuring, tracing, and improving performance across databases, APIs, and web/mobile apps.

I also care deeply about setting a high bar for engineering excellence. Lately, that has meant defining code review architecture and workflows while building internal AI tooling like agent skills, MCP connectors, automated review pipelines, and CI/CD verification loops. Earlier at ByteLearn, I mentored 10+ engineers and interns.

## <img src="./assets/slash.png" width="20" alt=""> Tech stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | <img src="./assets/logos/python.png" width="20" alt="">&nbsp;Python  <img src="./assets/logos/typescript.png" width="20" alt="">&nbsp;TypeScript  <img src="./assets/logos/javascript.png" width="20" alt="">&nbsp;JavaScript |
| **Backend** | <img src="./assets/logos/fastapi.png" width="20" alt="">&nbsp;FastAPI  <img src="./assets/logos/django.png" width="20" alt="">&nbsp;Django  <img src="./assets/logos/node-js.png" width="20" alt="">&nbsp;Node.js  <img src="./assets/logos/websockets.png" width="20" alt="">&nbsp;WebSockets |
| **Data & Pipelines** | <img src="./assets/logos/postgresql.png" width="20" alt="">&nbsp;PostgreSQL  <img src="./assets/logos/redis.png" width="20" alt="">&nbsp;Redis  <img src="./assets/logos/mongodb.png" width="20" alt="">&nbsp;MongoDB  <img src="./assets/logos/celery.png" width="20" alt="">&nbsp;Celery  <img src="./assets/logos/databricks.png" width="20" alt="">&nbsp;Databricks |
| **Web & Mobile** | <img src="./assets/logos/react.png" width="20" alt="">&nbsp;React  <img src="./assets/logos/next-js.png" width="20" alt="">&nbsp;Next.js  <img src="./assets/logos/react-native.png" width="20" alt="">&nbsp;React&nbsp;Native  <img src="./assets/logos/kotlin-android.png" width="20" alt="">&nbsp;Kotlin&nbsp;(Android) |
| **Cloud & Tooling** | <img src="./assets/logos/aws.png" width="20" alt="">&nbsp;AWS  <img src="./assets/logos/docker.png" width="20" alt="">&nbsp;Docker  <img src="./assets/logos/ci-cd.png" width="20" alt="">&nbsp;CI/CD  <img src="./assets/logos/sentry.png" width="20" alt="">&nbsp;Sentry  <img src="./assets/logos/maestro.png" width="20" alt="">&nbsp;Maestro |
| **Applied AI** | <img src="./assets/logos/llms.png" width="20" alt="">&nbsp;LLMs  <img src="./assets/logos/mcp.png" width="20" alt="">&nbsp;MCP  <img src="./assets/logos/agentic-workflows.png" width="20" alt="">&nbsp;Agentic&nbsp;Workflows |
| **Familiar With** | <img src="./assets/logos/go.png" width="20" alt="">&nbsp;Go  <img src="./assets/logos/java.png" width="20" alt="">&nbsp;Java  <img src="./assets/logos/cpp.png" width="20" alt="">&nbsp;C++  <img src="./assets/logos/kafka.png" width="20" alt="">&nbsp;Kafka  <img src="./assets/logos/kubernetes.png" width="20" alt="">&nbsp;Kubernetes |

## <img src="./assets/slash.png" width="20" alt=""> Arcade

In seventh grade, I took a game apart. This time I built one. **[Play Snake](https://vikas-kukreti.github.io/react-snake-game/)** or [peek under the hood](https://github.com/vikas-kukreti/react-snake-game).

<a href="https://vikas-kukreti.github.io/react-snake-game/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/snake-dark.gif">
    <img src="./assets/snake-light.gif" width="100%" alt="Play Snake in your browser">
  </picture>
</a>

<details>
<summary><strong>Bonus level: Can you spot the Python bug?</strong></summary>

Two players start separate games. What does the second player see?

```python
def eat(fruit, basket=[]):
    basket.append(fruit)
    return basket

eat("apple")
print(eat("cherry"))
```

<details>
<summary>Reveal the answer</summary>

`['apple', 'cherry']`. Python creates the default list once, when it defines the function. Both players share a basket. Use `basket=None` and create a fresh list inside the function when `basket is None`.

</details>
</details>

---

I'm always happy to chat about distributed systems, scaling products, or interesting engineering roles. [Connect on LinkedIn ↗](https://www.linkedin.com/in/vikas-kukreti)
