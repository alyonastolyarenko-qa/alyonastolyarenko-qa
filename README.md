<h1 align="center">👋 Hi, I'm Alyona — QA Engineer</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&pause=1000&color=F7AB0A&center=true&vCenter=true&width=520&lines=API+%7C+Web+%7C+Mobile+Testing;Postman+%7C+SQL+%7C+Network+Analysis;AI-Assisted+Testing;Learning+CI%2FCD+and+API+Security" alt="API, Web and Mobile Testing"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/alyona-stolyarenko-qa/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="https://t.me/a_stolyarenko13"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/></a>
  <a href="https://github.com/alyonastolyarenko-qa/Portfolio"><img src="https://img.shields.io/badge/QA_Portfolio-F7AB0A?style=for-the-badge" alt="QA Portfolio"/></a>
</p>

I test web and mobile applications and look under the hood: API requests, network traffic and data in the database. I turn what I find into clear bug reports and use AI to prepare test documentation faster.

## 🛠️ Tools

<table align="center">
<tr>
<td align="center" width="110"><img src="https://cdn.jsdelivr.net/npm/devicon@2.18.0/icons/postman/postman-original.svg" width="44" height="44" alt="Postman"/><br/><sub><b>Postman</b></sub></td>
<td align="center" width="110"><img src="https://cdn.jsdelivr.net/npm/devicon@2.18.0/icons/swagger/swagger-original.svg" width="44" height="44" alt="Swagger"/><br/><sub><b>Swagger</b></sub></td>
<td align="center" width="110"><img src="https://cdn.jsdelivr.net/npm/devicon@2.18.0/icons/chrome/chrome-original.svg" width="44" height="44" alt="DevTools"/><br/><sub><b>DevTools</b></sub></td>
<td align="center" width="110"><img src="https://cdn.jsdelivr.net/npm/devicon@2.18.0/icons/microsoftsqlserver/microsoftsqlserver-original.svg" width="44" height="44" alt="SQL"/><br/><sub><b>SQL</b></sub></td>
<td align="center" width="110"><img src="https://cdn.simpleicons.org/apachejmeter/D22128" width="44" height="44" alt="JMeter"/><br/><sub><b>JMeter</b></sub></td>
<td align="center" width="110"><img src="https://cdn.jsdelivr.net/npm/devicon@2.18.0/icons/jenkins/jenkins-original.svg" width="44" height="44" alt="Jenkins"/><br/><sub><b>Jenkins 🌱</b></sub></td>
</tr>
<tr>
<td align="center" width="110"><img src="https://cdn.simpleicons.org/linear/5E6AD2" width="44" height="44" alt="Linear"/><br/><sub><b>Linear</b></sub></td>
<td align="center" width="110"><img src="https://cdn.jsdelivr.net/npm/devicon@2.18.0/icons/jira/jira-original.svg" width="44" height="44" alt="Jira"/><br/><sub><b>Jira</b></sub></td>
<td align="center" width="110"><img src="https://cdn.simpleicons.org/testrail/65C179" width="44" height="44" alt="TestRail"/><br/><sub><b>TestRail</b></sub></td>
<td align="center" width="110"><img src="https://cdn.simpleicons.org/qase/4F46DC" width="44" height="44" alt="Qase"/><br/><sub><b>Qase</b></sub></td>
<td align="center" width="110"><img src="https://cdn.jsdelivr.net/npm/devicon@2.18.0/icons/androidstudio/androidstudio-original.svg" width="44" height="44" alt="Android Studio"/><br/><sub><b>Android Studio</b></sub></td>
<td align="center" width="110"><img src="https://cdn.jsdelivr.net/npm/devicon@2.18.0/icons/git/git-original.svg" width="44" height="44" alt="Git"/><br/><sub><b>Git</b></sub></td>
</tr>
</table>

## 🔍 What I do with them

<sub>Click a tool to see details and examples 👇</sub>

<details open>
<summary><b>📮 Postman — API testing</b></summary>

- Build requests and collections with environments and variables
- Import Swagger / OpenAPI files (JSON, YAML) and extend positive scenarios with negative ones
- Write pre-request and post-response scripts, on my own and with AI assistance
- Chain requests: create a user, save the ID, then read, update and delete that user
- Capture browser traffic with Postman Interceptor, then modify and resend the requests
- Run collections in Collection Runner and build request flows in Postman Flows
- Create mock servers and response visualizations

**Examples:** [GO Rest collection](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/postman/GO%20Rest.postman_collection.json) · [Mock server](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/postman/Creating%20Mock%20Service.png) · [Flow](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/postman/Pet%20Flows.png) · [Visualization](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/postman/Vizualization.png)

</details>

<details>
<summary><b>🔐 API security — first practical checks</b></summary>

- **IDOR / BOLA:** take a request from DevTools as cURL, import it into Postman, change object IDs and check whether another user's data is accessible
- **Brute-force protection:** run a password list against a login request and check how the system reacts
- **Negative scenarios:** invalid data, missing fields, wrong or missing authorization

</details>

<details>
<summary><b>🌐 DevTools, Postman Interceptor — network analysis</b></summary>

- Inspect request and response headers, body and status codes
- Use the Console, Network and Elements tabs in DevTools to find the cause of a bug
- Copy a request as cURL and replay it in the terminal or Postman
- Analyze which resources the browser loads with a page

**Examples:** [cURL](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/additional-artifacts/CURL.pdf) · [How a browser loads a page](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/additional-artifacts/How%20browser%20loads%20the%20web%20page%20task%20%5BO.Stolyarenko%5D%20-%20Sheet1.pdf)

</details>

<details>
<summary><b>🗄️ SQL — working with data</b></summary>

- Select and filter data, join tables
- Use GROUP BY, COUNT, SUM and subqueries
- Create and change tables and records

**Examples:** [JOIN queries](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/additional-artifacts/SQL_%20JOIN%20is%20back%20task%20%5BO.Stolyarenko%5D.pdf) · [SQL practice](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/additional-artifacts/SQL-2.pdf) · [SQL basics](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/additional-artifacts/SQL%20is%20easy%20task%20%5BO.Stolyarenko%5D.pdf)

</details>

<details>
<summary><b>📈 JMeter — load testing</b></summary>

- Run basic load tests with 200 users and check how the system behaves under load

</details>

<details open>
<summary><b>🐞 Linear — bug tracking</b></summary>

- Reported **250+ bugs** in Linear

</details>

<details>
<summary><b>📋 Jira, TestRail, Qase — test documentation</b></summary>

- Write test plans, test cases, checklists and bug reports
- Apply equivalence partitioning, boundary values, pairwise and state transition techniques
- Describe requirements and risks

**Examples:** [Test plan: Huntd](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/additional-artifacts/Test_Plan_for_Huntd%28webmobile%29.pdf) · [Test cases in TestRail](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/test-cases/Master%20-%20TestRail.pdf) · [Bug reports: PetStore](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/bug-report/STLC%20task%20%5BO.Stolyarenko%5D%20-%20Bugs.pdf) · [Checklist: Juice Shop](https://github.com/alyonastolyarenko-qa/Portfolio/blob/main/checklist/Checklist%20for%20Juice%20Shop%20-%20Login%20form.pdf)

</details>

<details>
<summary><b>🌿 Git, SourceGit — version control</b></summary>

- Commit and publish changes with SourceGit
- Update requirements and keep their change history in a repository

</details>

<details open>
<summary><b>🤖 AI in my QA work</b></summary>

- Create custom AI skills that help prepare checklists and test cases
- Draft test plans, test cases and checklists for a specific feature with AI, then review and refine them
- Use AI to write Postman scripts

</details>

## 🌱 Currently learning

<p>
  <img src="https://img.shields.io/badge/CI%2FCD-Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white" alt="CI/CD with Jenkins"/>
  <img src="https://img.shields.io/badge/API_Security-OWASP-E34F26?style=for-the-badge&logo=owasp&logoColor=white" alt="API security"/>
  <img src="https://img.shields.io/badge/Test_Automation-Playwright-2EAD33?style=for-the-badge" alt="Playwright"/>
</p>

## 📚 Books

| Book | Author | Status |
|---|---|---|
| [Hacking APIs](https://nostarch.com/hacking-apis) | Corey J. Ball | 📖 Reading now |

## 🎓 Education

**Courses:** QA Manual (Mate academy) · QA Basics (Projector Institute) · QA Course (NoLimit School)

<details>
<summary><b>📜 Certificates (8)</b></summary>

- [Postman API Fundamentals Student Expert](https://badgr.com/public/assertions/68360cf35087f10962273e6f)
- [JMeter: Performance and Load Testing](https://www.linkedin.com/learning/certificates/182daac56b9856d4fba54c78ce287e914e26abaddfcf86ea82c7506ca5fa468e)
- [Chrome Web Developer Tools](https://www.linkedin.com/learning/certificates/5e20e1c875be6fdf82e21fa4a17326df7bdf68c36d35cb4cb6c682d97e46c1b4)
- [Agile Project Management with Jira Cloud (1–3)](https://www.linkedin.com/learning/certificates/22ae64a1d71f6f9879059a476db62fa7984a3e4db9a9cf3c16cb4fd683fe3c43)
- [Scrum: The Basics](https://www.linkedin.com/learning/certificates/f4fc2c422648b91c4f798b77a20c93816ae98e54aa88d4aa4c15b518b0e162b3)
- [Introduction to Web APIs](https://www.linkedin.com/learning/certificates/20e8aa2fda2c3b9dba7332e8ff2f0dd7e8ab1687c888e7f1873d6874a53870d9)
- [Networking Basics](https://www.linkedin.com/learning/certificates/b5ec2f707e39e3fda1d7db3ea9ffbe5a7313b1f23844c728f8f218946ad32c0f)
- [SmallTalk English Speaking Level Test](https://cabinet.smalltalk2.me/certificates/0b4fc807)

</details>

## 📬 Contact

[LinkedIn](https://www.linkedin.com/in/alyona-stolyarenko-qa/) · [Telegram](https://t.me/a_stolyarenko13) · estolarenko5@gmail.com
