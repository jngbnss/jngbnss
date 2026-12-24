<div align="center">

# Jongbin Moon · 문종빈

<p>
<img src="https://img.shields.io/badge/BACKEND%20DEVELOPER-1F2937?style=for-the-badge" alt="BACKEND DEVELOPER" />
<img src="https://img.shields.io/badge/JAVA%20%26%20SPRING-6DB33F?style=for-the-badge&amp;logo=spring&amp;logoColor=white" alt="JAVA &amp; SPRING" />
<img src="https://img.shields.io/badge/SSAFY-1479B8?style=for-the-badge" alt="SSAFY" />
</p>

**Building features, then looking deeper into data consistency and service reliability.**

I'm transitioning from semiconductor equipment engineering to backend development.<br/>
At SSAFY, I've worked on authentication, trade settlement, and real-time communication in team projects.

[한국어](./README.md) · **English**

[ Projects ](#projects) · [ Tech Stack ](#tech-stack) · [ Solved.ac ](https://solved.ac/javajngbn/)

<sub>Mechanical Engineering → Semiconductor Equipment → Backend Development</sub>

</div>

---

### 🎯 What I Work On

| Data consistency | Performance & reliability | Authentication & access |
| :--- | :--- | :--- |
| Consistent trades, wallets, and settlement | Fewer repeated queries; isolating slow connections | Account changes, permissions, and update conflicts |

<a id="projects"></a>

### 🚀 Selected Projects

Selected backend contributions to team projects at Samsung Software AI Academy for Youth (SSAFY).

<table>
<tr><td width="10000">
<p><img src="https://img.shields.io/badge/REAL--TIME%20MULTIPLAYER-167D8D?style=for-the-badge" alt="REAL-TIME MULTIPLAYER" /></p>
<h3>🌐 Dongle Seoul — 3D Multiplayer Web Game</h3>
<p><a href="https://github.com/jngbnss/dongle-seoul"><img src="./assets/projects/dongle-seoul.png" alt="Service screenshot · Gwanghwamun Square" width="860" /></a><br/><sub>Service screenshot · Gwanghwamun Square</sub></p>
<p>A game where players explore Seoul, play minigames, and meet other users in real time.</p>
<p><img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/WebSocket-167D8D?style=flat-square" alt="WebSocket" /></p>
<p><strong>Engineering focus · Real-time connection reliability and query optimization</strong></p>
<ul>
<li><strong>Contributions:</strong> Vehicle generation and customization with marketplace integration; AI resident and admin features</li>
<li><strong>Improvements:</strong> Replaced repeated SQL queries in friend-list retrieval with batch queries; improved outbound messaging to isolate slow WebSocket connections</li>
</ul>
<p><a href="https://github.com/jngbnss/dongle-seoul"><strong>Overview & engineering notes ↗</strong></a></p>
<p><a href="https://lab.ssafy.com/s15-final/S15P31B206"><img src="https://img.shields.io/badge/SOURCE%20CODE-167D8D?style=flat-square&amp;logo=gitlab&amp;logoColor=white" alt="SOURCE CODE" /></a></p>
</td></tr>
</table>

<table>
<tr><td width="10000">
<p><img src="https://img.shields.io/badge/GAME%20ECONOMY-9262CF?style=for-the-badge" alt="GAME ECONOMY" /></p>
<h3>🐾 Hanjjak — Desktop Idle Web Pet Game</h3>
<p><a href="https://github.com/jngbnss/hanjjak"><img src="./assets/projects/hanjjak.jpg" alt="Live service screenshot · Sign-in" width="860" /></a><br/><sub>Live service screenshot · Sign-in</sub></p>
<p>A desktop companion game featuring pet raising, battles, and item trading.</p>
<p><img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&amp;logo=kotlin&amp;logoColor=white" alt="Kotlin" />
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" /></p>
<p><strong>Engineering focus · Consistent trade settlement and fewer database round trips</strong></p>
<ul>
<li><strong>Contributions:</strong> Initial marketplace, wallet, settlement mail, and offline reward features</li>
<li><strong>Improvements:</strong> Measured trading workloads; refined order-book read locking and batched settlement writes</li>
</ul>
<p><a href="https://github.com/jngbnss/hanjjak"><strong>Overview & engineering notes ↗</strong></a></p>
<p><a href="https://lab.ssafy.com/s15-bigdata-dist-sub1/S15P21B107"><img src="https://img.shields.io/badge/SOURCE%20CODE-9262CF?style=flat-square&amp;logo=gitlab&amp;logoColor=white" alt="SOURCE CODE" /></a></p>
</td></tr>
</table>

<table>
<tr><td width="10000">
<p><img src="https://img.shields.io/badge/AI%20KNOWLEDGE%20PLATFORM-2763B4?style=for-the-badge" alt="AI KNOWLEDGE PLATFORM" /></p>
<h3>📚 AJT — AI-Powered Internal Knowledge &amp; Scheduling Platform</h3>
<p><a href="https://github.com/jngbnss/ajt-showcase"><img src="./assets/projects/ajt.png" alt="Service screenshot · Wiki management" width="860" /></a><br/><sub>Service screenshot · Wiki management</sub></p>
<p>A service that turns internal documents into an AI-managed wiki and provides access to knowledge and schedules according to user permissions.</p>
<p><img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&amp;logo=openjdk&amp;logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" />
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&amp;logo=springsecurity&amp;logoColor=white" alt="Spring Security" />
<img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&amp;logo=hibernate&amp;logoColor=white" alt="JPA" />
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&amp;logo=mysql&amp;logoColor=white" alt="MySQL" /></p>
<p><strong>Engineering focus · Current permissions and conflict handling after authentication</strong></p>
<ul>
<li><strong>Contributions:</strong> Authentication and password management; user, department, scheduling, and inquiry features</li>
<li><strong>Improvements:</strong> Document and wiki access control; scheduling and inquiry conflict handling; account-status and permission revalidation for existing JWTs</li>
</ul>
<p><a href="https://github.com/jngbnss/ajt-showcase"><strong>Overview & engineering notes ↗</strong></a></p>
<p><a href="https://lab.ssafy.com/s15-webmobile2-sub1/S15P11B106"><img src="https://img.shields.io/badge/SOURCE%20CODE-2763B4?style=flat-square&amp;logo=gitlab&amp;logoColor=white" alt="SOURCE CODE" /></a> <a href="https://www.youtube.com/watch?v=fk7IhHb2eV8"><img src="https://img.shields.io/badge/DEMO-2763B4?style=flat-square&amp;logo=youtube&amp;logoColor=white" alt="DEMO" /></a></p>
</td></tr>
</table>

<sub>Public showcase repositories contain screenshots and engineering notes. Original source repositories are on SSAFY GitLab and may require access.</sub>

<a id="tech-stack"></a>

### 🛠️ Tech Stack

<p><strong>Backend</strong></p>
<p>
<img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&amp;logo=openjdk&amp;logoColor=white" alt="Java" />
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&amp;logo=kotlin&amp;logoColor=white" alt="Kotlin" />
<img src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&amp;logo=springboot&amp;logoColor=white" alt="Spring Boot" />
<img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&amp;logo=springsecurity&amp;logoColor=white" alt="Spring Security" />
<img src="https://img.shields.io/badge/Spring%20Data%20JPA-59666C?style=for-the-badge&amp;logo=hibernate&amp;logoColor=white" alt="Spring Data JPA" />
</p>

<p><strong>Database</strong></p>
<p>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&amp;logo=mysql&amp;logoColor=white" alt="MySQL" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&amp;logo=postgresql&amp;logoColor=white" alt="PostgreSQL" />
</p>

<p><strong>Tools & Problem Solving</strong></p>
<p>
<img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&amp;logo=git&amp;logoColor=white" alt="Git" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&amp;logo=docker&amp;logoColor=white" alt="Docker" />
<img src="https://img.shields.io/badge/IntelliJ%20IDEA-5B4FE8?style=for-the-badge&amp;logo=intellijidea&amp;logoColor=white" alt="IntelliJ IDEA" />
<img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&amp;logo=cplusplus&amp;logoColor=white" alt="C++" />
</p>

### 🌱 Learning & Interests

- **Data consistency:** Transactions, concurrency control, and reliable trade settlement
- **Performance & reliability:** SQL query optimization, load measurement, and failure isolation for real-time connections
- **CS fundamentals:** Operating systems, databases, and networking
- **Algorithms:** Problem solving with C++ and Java

### 🧩 Problem Solving

[![Solved.ac Profile](https://mazassumnida.wtf/api/v2/generate_badge?boj=javajngbn)](https://solved.ac/javajngbn/)

### ☕ Beyond Code

- 🎓 Mechanical engineering graduate and former semiconductor equipment engineer
- 🎖️ Completed military service as a sergeant and mortar observer in the 8th Mechanized Infantry Division
- 🏋️ I enjoy weight training and running.
- 🌏 I'm studying English with the goal of working as a developer in a global environment. Feel free to say hello!

---

<div align="center">

Learning by understanding problems, building solutions, and verifying the results.

</div>
