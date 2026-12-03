<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <img src="docs/hero-light.svg" alt="Tibeb Painting Sale: Backend services for an art marketplace where painters sell their work." width="100%">
</picture>

<p align="center">
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Quick_start-30363d?style=for-the-badge" alt="Quick start"></a>
  <br>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"> <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
</p>

<table>
  <tr>
    <td width="50%" valign="top">🖼️&nbsp; Create, update and delete painting listings, with image upload</td>
    <td width="50%" valign="top">🎨&nbsp; Browse paintings by genre, name or artist</td>
  </tr>
  <tr>
    <td width="50%" valign="top">❤️&nbsp; Like and unlike paintings, and mark them as sold</td>
    <td width="50%" valign="top">🔐&nbsp; Register or sign in with a Google ID token</td>
  </tr>
  <tr>
    <td width="50%" valign="top">🎨&nbsp; Save paintings and keep a list of purchases per user</td>
    <td width="50%" valign="top">🚀&nbsp; Deployment scripts for each service</td>
  </tr>
</table>

<details>
<summary><b>🧭 How it works</b></summary>

```mermaid
flowchart LR
  C([Client]) --> PS[Painting service]
  C --> US[User service]
  PS --> PD[(MongoDB<br/>paintings)]
  US --> UD[(MongoDB<br/>users)]
  US -->|Google ID token| G[Google sign-in]
```

</details>

<a id="-quick-start"></a>

<details>
<summary><b>🚀 Quick start</b></summary>

Set `spring.data.mongodb.uri` in each service's `src/main/resources/application.properties`, then start each one:

```bash
cd backend/painting_ms
./mvnw spring-boot:run
```

```bash
cd backend/user_management_ms
./mvnw spring-boot:run
```

</details>

<details>
<summary><b>🧠 Key decisions</b></summary>

- Paintings and users are separate services, each with its own MongoDB database, so they can be deployed and scaled on their own.
- Users keep lists of saved and bought painting IDs, rather than the painting service tracking buyers.

</details>

<details>
<summary><b>🧰 Tech stack</b></summary>

| Layer | Tools |
| --- | --- |
| Language | Java 17 |
| Framework | Spring Boot 3, Spring Web, Spring Security, Lombok |
| Database | MongoDB (Spring Data MongoDB) |
| Build | Maven |

</details>

<details>
<summary><b>📁 Project structure</b></summary>

```text
backend/
  painting_ms/          listings, images, likes, sales
  user_management_ms/   accounts, Google sign-in, saved and bought
mobile/client/          Flutter client (started)
```

</details>

<p align="right"><sub>Made by <a href="https://github.com/Zalbo-GJ">Zalbo</a> · more projects on my profile</sub></p>
