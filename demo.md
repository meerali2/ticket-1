# 🎤 Sprint-3 Mock Interview Guide — CI Implementation + Dev Infra + IaC (Question Bank & Model Answers)

> **Ye file kya hai?** Sprint-3 ke poore backlog ke upar ek **mock interview ki taiyari**: interviewer kaise-kaise sawal pooch sakta hai (basic se advanced tak, **cross-questions** ke saath), aur har sawal ka **possible answer** (Hinglish mein, interview mein bolne layak). Har topic ke saath concept, commands, pipeline/code snippets, common errors aur troubleshooting scenarios bhi hain.
>
> **Source:** Backlog (Jira table) + general DevOps knowledge. Tumhare apne tickets ⭐ se marked hain aur unka "apni kahani" (STAR) wala answer alag section mein hai. Jo cheezein tumhare actual kaam se match karni chahiye (tool choice, repo/folder names), wahan `✏️ apne hisaab se edit karo` likha hai.
>
> **Pichli guides se link:** Jenkins/Ansible/SonarQube/Git ke basics **Sprint-0 README** mein hain (§15 Ansible, §16 Shared Library, §17 SonarQube, §18-19 VCS/Branching). OTMS app (Employee-Go, Salary-Java, Attendance-Python, Notification-Python, Frontend-React) ka architecture **Sprint-01 README** mein hai. Yahan unhe repeat nahi kiya, sirf `Sprint-0 §N` / `Sprint-01 §N` ka pointer hai.

---

## 📑 Table of Contents

1. [Mock Interview Kaise Hota Hai (Format + Tareeka)](#1-mock-interview-kaise-hota-hai-format--tareeka)
2. [Sprint-3 Ka Map (Backlog → Guide)](#2-sprint-3-ka-map-backlog--guide)
3. [Round 1 — Intro aur Sprint Overview (Model Answers)](#3-round-1--intro-aur-sprint-overview-model-answers)
4. [Jenkins Setup (Authentication, Authorization, Plugins, Ansible Role/Playbook)](#4-jenkins-setup-authentication-authorization-plugins-ansible-roleplaybook)
5. [Pipeline Styles aur Stage Execution Flows](#5-pipeline-styles-aur-stage-execution-flows)
6. [Generic CI Checks: Cred Scanning, Licence Scanning, Notification, AMI, Commit Sign-off](#6-generic-ci-checks-cred-scanning-licence-scanning-notification-ami-commit-sign-off)
7. [Shared Library Design (vars / src) aur Resource Optimization](#7-shared-library-design-vars--src-aur-resource-optimization)
8. [Language-wise CI: Java, React, Python, GoLang](#8-language-wise-ci-java-react-python-golang)
9. [SonarQube: Authentication, Authorization, Quality Gates, Extensions, Ansible](#9-sonarqube-authentication-authorization-quality-gates-extensions-ansible)
10. [Application CI Pipelines (OTMS: Attendance, Employee, Salary, Notification, Frontend)](#10-application-ci-pipelines-otms-attendance-employee-salary-notification-frontend)
11. [AWS IAM (Identity and Access Management)](#11-aws-iam-identity-and-access-management)
12. [AWS Network Skeleton (VPC, Subnets, IGW, NAT, Route Tables, NACL, SG, LB, SSH Key, Route 53)](#12-aws-network-skeleton-vpc-subnets-igw-nat-route-tables-nacl-sg-lb-ssh-key-route-53)
13. [Per-Service Infra (Instances, Auto Scaling, Security Group, Listener Rules) + Manual DB Setup](#13-per-service-infra-instances-auto-scaling-security-group-listener-rules--manual-db-setup)
14. [Terraform: Static vs Module (Documentation + ⭐ Comparison)](#14-terraform-static-vs-module-documentation---comparison)
15. [Design Ansible Role: ScyllaDB, PostgreSQL, Redis (Design Doc)](#15-design-ansible-role-scylladb-postgresql-redis-design-doc)
16. [Beyond Expectation: Cost Optimization (Graviton / AMD / Intel + Pricing Calculator)](#16-beyond-expectation-cost-optimization-graviton--amd--intel--pricing-calculator)
17. [🛠️ Scenario / Troubleshooting Round (Mock Interview ka sabse tough hissa)](#17--scenario--troubleshooting-round-mock-interview-ka-sabse-tough-hissa)
18. [Behavioral Round + Demo Preparation](#18-behavioral-round--demo-preparation)
19. [⚡ Rapid-Fire (ek line ke jawab)](#19--rapid-fire-ek-line-ke-jawab)
20. [Cheat Sheets](#20-cheat-sheets)
21. [Notes / Assumptions (Honest)](#21-notes--assumptions-honest)

---

# 1. Mock Interview Kaise Hota Hai (Format + Tareeka)

## 1.1 Rounds (typical)

| Round | Time | Kya poochha jaata hai | Is guide mein |
|---|---|---|---|
| **R1: Intro + Sprint overview** | 5-10 min | "Apna kaam batao", sprint mein kya kiya | §2, §3 |
| **R2: Concept deep-dive** | 20-30 min | Jenkins, pipelines, scanning tools, AWS, Terraform, Ansible, Cost | §4 - §16 |
| **R3: Hands-on / "demo" sawal** | 15-20 min | "Ye stage kaise likhoge?", commands, config | Snippets har section mein |
| **R4: Scenario / troubleshooting** | 15-20 min | "Ye fail ho jaye toh?" | §17 |
| **R5: Design / Cost / Trade-offs** | 10-15 min | CI platform design, Graviton vs Intel, module vs static | §14 - §16, §17.5 |
| **R6: Behavioral** | 5-10 min | Teamwork, challenges, learning | §18 |

> Sprint-3 ke backlog mein khud likha hai: **"Demo of the setup to Pre & L0 reviewers"**, **"Explore on the pipeline stage execution flows"**, **"All the resources should be optimally used"**, **"Explore the various methods of user & group creation"**, **"All possible plugin installation methods"**, **"How can configurations be managed via Ansible"**, **"Explore the potential LB options"**. Ye lines seedha interview sawal ban sakti hain, isliye inke answers ko khaas dhyan se tayyar kiya hai.

## 1.2 Har sawal ka jawab dene ka framework (⭐ yaad rakho)

```text
1. DEFINE   → ek line mein kya hai
2. WHY      → kyun chahiye / kaunsi problem solve karta hai
3. HOW      → kaise kaam karta hai (steps / flow / command)
4. MY WORK  → maine isse kaise use kiya (sprint ka example)
5. TRADE-OFF→ fayde/nuksan, alternatives
6. FAIL     → kab toot-ta hai aur kaise debug karte ho
```
**Tip:** Agar kuch nahi pata, seedha bolo "Mujhe exact detail yaad nahi, par main aise verify karunga: ..." (docs / `--help` / test). Galat confident answer se behtar hai.

## 1.3 Sawal ke levels (is guide mein labels)

| Label | Matlab |
|---|---|
| 🟢 | Basic (definition) |
| 🟡 | Intermediate (kaise kaam karta hai, commands) |
| 🔴 | Advanced (design, trade-offs, edge cases) |
| 🧨 | Cross-question (interviewer ka follow-up) |
| 🛠️ | Scenario / troubleshooting |

---

# 2. Sprint-3 Ka Map (Backlog → Guide)

## 2.1 Epics aur tickets

| Epic | Tickets (sub-tasks) | Guide section |
|---|---|---|
| **CI Implementation → Jenkins Setup** | Authentication, Authorization (Dev/QA Execute, DevOps All), Plugins installation, Jenkins **playbook**, Jenkins **role** | §4 |
| **CI Implementation → SonarQube** | Authentication, Authorization, **Quality Gates**, SonarQube playbook, SonarQube role | §9 |
| **Generic CI checks** (Declarative / Scripted / Shared Library): | **Cred Scanning, Licence Scanning, Notification, AMI, Commit Sign-off** | §6, §7 |
| **Java CI** (Declarative / Scripted / Shared Library): | Code compilation, Static code analysis, Bugs analysis, Unit testing, DAST, Dependency scanning | §8 |
| **React CI** (3 styles): | same 6 stages | §8 |
| **Python CI** (3 styles): | Code coverage / compilation, Static analysis, Bugs, Unit testing, DAST, Dependency scanning | §8 |
| **GoLang CI** (3 styles): | same 6 stages | §8 |
| **App CI pipelines** | Attendance, **Employee**, Salary, Notification, Frontend (shared library se) | §10 |
| **Manual Dev Infra → IAM** | Custom policies, pre-existing policies, users/groups, roles | §11 |
| **Manual Dev Infra → Network skeleton** | VPC, Subnets, NAT/IGW/Route tables, **NACL**, Security Groups, Load Balancers, SSH key, Route 53 | §12 |
| **Manual Dev Infra → Per-service infra** | Employee, **Salary**, Attendance, Notification, **Frontend**: Instances, Auto Scaling, Security Group, Listener rules | §13 |
| **Manual DB setup** | ScyllaDB, PostgreSQL, Redis (instances, SG, LB options) | §13.6 |
| **Terraform Module/Static** | Static doc, Module doc, **Comparison doc** | §14 |
| **Design Ansible role** | ScyllaDB, PostgreSQL, Redis (design doc only) | §15 |
| **Beyond Expectation → Cost Optimization** | Graviton/ARM, AMD, Intel, comparison, AWS Pricing Calculator, manual-infra comparison | §16 |

## 2.2 ⭐ Tumhare tickets (`Vashishtha Prakash` rows, counterpart ke saath)

| # | Epic → Task → Sub-task | Counterpart | Style | Section |
|---|---|---|---|---|
| 1 | Declarative Jenkins Pipeline → **Cred Scanning** | Amrendra | Declarative | §6.1 |
| 2 | Shared Library → **Licence Scanning** | Rahul | Shared Library (`vars`) | §6.2 |
| 3 | Java Scripted Pipeline → **Static code analysis** | Vikas | Scripted | §8.1, §9 |
| 4 | React Declarative Pipeline → **Code compilation** | Amrendra | Declarative | §8.2 |
| 5 | React Scripted Pipeline → **Dependency scanning** | Yogesh | Scripted | §8.2 |
| 6 | Python Declarative Pipeline → **DAST** | Yogesh | Declarative | §8.3 |
| 7 | Python Shared Library → **Unit Testing** | Amrendra | Shared Library | §8.3 |
| 8 | GoLang Scripted Pipeline → **Bugs analysis** | Harsh | Scripted | §8.4 |
| 9 | **Employee CI** (Employee API, shared library se) | Mansoor | App CI | §10 |
| 10 | Manual Dev Infra → VPC → **Setup NACL rules** | Amrendra | AWS | §12.5 |
| 11 | Infra for Salary → **Security Group** | Yogesh | AWS | §13 |
| 12 | Infra for Frontend → **Instances** | Rahul | AWS | §13 |
| 13 | Terraform → **Comparison Document** (module vs static) | Yogesh | Terraform | §14 |

> 💡 **Counterpart** = jiske saath tum us ticket ka review/pair/cross-check karte ho. Interview mein bolo: "Is ticket mein mera counterpart X tha, humne ek-dusre ka kaam cross-verify kiya."

---

# 3. Round 1 — Intro aur Sprint Overview (Model Answers)

## 3.1 "Apne baare mein / apne sprint ke baare mein batao" (60-90 sec)

> "Sprint-3 mein humara focus **CI Implementation** aur **AWS Dev infra** par tha. CI mein humne Jenkins ko Ansible role/playbook se setup kiya (authentication, role-based authorization, plugins), SonarQube ko quality gates ke saath configure kiya, aur 4 languages (Java, React, Python, Go) ke liye CI pipelines banayi, **teen tareeke se**: Declarative, Scripted aur Shared Library. Har pipeline mein generic checks (credential scanning, licence scanning, commit sign-off, notification, AMI) aur language-specific stages (compile, static analysis, bugs analysis, unit test, DAST, dependency scan) the. Infra side par AWS mein manually IAM, VPC (subnets, NAT, IGW, NACL, security groups), load balancers aur har OTMS service ka instances/ASG setup kiya, aur Terraform ke module vs static ka comparison document banaya. Beyond-expectation mein Graviton, AMD aur Intel instances ka cost comparison kiya."

## 3.2 ⭐ "Tumhare apne tickets kaunse the?" (STAR answers)

> ✏️ **Ye answers tumhare actual kaam par based hain (Shared Library `vars`/`src`, Trivy binary workspace mein download, `notifyPipeline`, Go scripted pipeline). Jahan tumhare implementation mein fark ho, wahan edit kar do.**

**① Shared Library — Licence Scanning (⭐ sabse strong story)**
- **Situation:** Alag-alag repos mein licence scan ka code copy-paste ho raha tha.
- **Task:** Ek reusable shared library function banana (`vars/` se), jo kisi bhi repo (jaise Frontend) par licence scan chala sake.
- **Action:** Library function `Trivy` ko seedha **workspace mein binary download** karti hai (agent par install ki zaroorat nahi, **Docker use nahi kiya**), `trivy fs --scanners license` chalati hai, report archive karti hai, aur policy ke hisaab se build fail/unstable karti hai. Jenkinsfile khud repo checkout karta hai, library sirf scanning logic deti hai.
- **Result:** Koi bhi Jenkinsfile ek line (`licenceScan(...)`) se scan le sakti hai; agent setup par dependency nahi.
- **Trade-off jo bol sakte ho:** Binary download har run mein time leta hai, isliye version pin + checksum verify + cache kar sakte hain; alternative: agent image mein pre-install.

**② Declarative Pipeline — Cred Scanning**
> "Declarative pipeline mein `Credential Scan` stage banayi (Gitleaks/TruffleHog jaisa tool), jo working tree aur git history dono scan karti hai. Secret milne par build fail hoti hai, report archive hoti hai, aur Slack/email notification jaati hai. False positives ke liye allowlist file rakhi."

**③ Scripted Pipeline — GoLang Bugs analysis (Employee API)**
> "Employee API (Go) ke liye scripted Jenkinsfile banayi: `node { stage(...) { ... } }` structure, jisme `go vet`, `staticcheck`/`golangci-lint` aur `gosec` se bugs analysis hota hai. Failure par `try/catch/finally` se failed stage aur reason capture karke shared library ke `notifyPipeline` se Slack + email bheja."

**④ React — Declarative (Code compilation) aur Scripted (Dependency scanning)**
> "Declarative mein `npm ci` + `npm run build` stage (Node version pinned). Scripted mein `npm audit` / Trivy se dependency vulnerabilities scan karke severity threshold par build fail ya unstable."

**⑤ Python — Declarative DAST aur Shared Library Unit Testing**
> "DAST ke liye app ko test environment mein chalake OWASP ZAP baseline scan chalaya. Shared library mein `pythonUnitTest` function banaya (pytest + coverage + JUnit XML publish), taaki saare Python repos same function use karein."

**⑥ Employee CI**
> "Employee API ke liye end-to-end CI shared library se: checkout → sign-off check → cred scan → build → vet/lint → unit tests (coverage) → SonarQube + quality gate → dependency + licence scan → artifact → notification."

**⑦ AWS: NACL, Salary SG, Frontend instances**
> "VPC mein subnet-level NACL rules (stateless, isliye ephemeral ports 1024-65535 return traffic ke liye allow kiye), Salary API ka security group (ALB SG se sirf app port, SSH sirf admin IP), aur Frontend ke instances (Nginx + React build) bana ke ASG/ALB ke saath verify kiya."

**⑧ Terraform Comparison Document**
> "Module aur static Terraform ka comparison: reusability, maintainability, blast radius, use cases aur best practices; recommendation: repeated components (VPC, EC2/ASG, SG) ke liye modules, one-off/environment glue ke liye static root config."

## 3.3 🧨 Intro ke follow-up sawal

**Q. Is sprint mein sabse challenging kaam kaunsa tha?**
> Template: "Shared library mein licence scanning kyunki wahan tool ko agent par bina install kiye chalana tha. Binary workspace mein download karni padi, version pin karna padha, aur Jenkins CPS/Groovy ke karan kuch steps ko `sh` mein rakhna pada. Maine library ko chhote functions mein tod kar test kiya."

**Q. Teen pipeline styles (Declarative/Scripted/Shared Library) kyun banwaye gaye?**
> "Taaki hum trade-offs samajh sakein: Declarative readable aur structured; Scripted flexible; Shared Library reusable aur DRY. Real projects mein aksar **Declarative Jenkinsfile + Shared Library** ka combination best hota hai."

**Q. Counterpart ka kya role tha?**
> "Cross-review: ek-dusre ke pipeline/infra ko test karna aur demo ke liye feedback dena."

---
# 4. Jenkins Setup (Authentication, Authorization, Plugins, Ansible Role/Playbook)

## 4.1 Jenkins architecture (base concepts jo poochhe jaate hain)

```text
Developer → Git push → (Webhook / Poll SCM) → Jenkins Controller
                                                 |  schedule
                                      ┌──────────┼──────────┐
                                      v          v          v
                                  Agent 1     Agent 2     Agent N   (label: linux, java, docker...)
                                  [executors] [executors] [executors]
                                      |
                                      v   workspace: $JENKINS_HOME/workspace/<job> (controller par) / agent ka remote FS
```

| Term | Matlab |
|---|---|
| **Controller** (purana naam master) | UI, config, job scheduling, plugins; builds yahan nahi chalane chahiye (best practice) |
| **Agent / Node** | Machine jo build chalati hai (SSH ya inbound/JNLP se connect) |
| **Executor** | Agent par ek parallel build slot |
| **Label** | Agent ka tag (`agent { label 'java17' }`) |
| **Workspace** | Build ke liye working directory |
| `JENKINS_HOME` | Saari config, jobs, plugins, secrets (`/var/lib/jenkins`) |
| **Job types** | Freestyle, Pipeline, Multibranch Pipeline, Folder, Organization folder |
| **Jenkinsfile** | Pipeline-as-code, repo mein |

**Ports/paths:** UI `8080`; initial password `/var/lib/jenkins/secrets/initialAdminPassword`; logs `journalctl -u jenkins`; Java 17/21 chahiye.

## 4.2 Authentication setup (**"kaun ho tum?"**)

**Authentication = identity verify karna.** Jenkins mein ise **Security Realm** kehte hain (Manage Jenkins → Security).

| Security Realm | Kab use hota hai |
|---|---|
| **Jenkins' own user database** | Chhote setup, demo (users Jenkins ke andar) |
| **LDAP / Active Directory** | Company directory se SSO-like login |
| **GitHub Authentication (OAuth)** | GitHub accounts se login (team/org based) |
| **SAML / OpenID Connect (Okta, Azure AD, Keycloak)** | Enterprise SSO |
| **Unix user/group database** | Server ke OS users |
| Delegate to servlet container | Tomcat realm jaisa |

**Setup ke steps (own database ka example, demo ke liye):**
1. Setup wizard mein admin user banao (ya `initialAdminPassword` use karo).
2. Manage Jenkins → Security → Security Realm = *Jenkins' own user database*, **"Allow users to sign up" band**.
3. Admin ka strong password, MFA (SSO provider se).
4. Automation ke liye password ki jagah **API token** (User → Configure → API Token).
5. **CSRF protection** (crumb issuer) ON rakho; agent-to-controller security ON.
6. Demo reviewers ko dikhao: login fail (wrong password), login success, anonymous user ko kuch nahi dikhta.

**Interview Q&A**

🟢 **Q1. Authentication aur Authorization mein farak?**
> Authentication = tum kaun ho (login). Authorization = tum kya kar sakte ho (permissions). Jenkins mein pehla **Security Realm** se, doosra **Authorization Strategy** se.

🟡 **Q2. Jenkins mein authentication ke options kya hain? Tumne kaunsa chuna aur kyun?**
> Own DB, LDAP/AD, GitHub OAuth, SAML/OIDC. Lab/dev setup mein own DB (simple), par production mein SSO (LDAP/OIDC) chunta hoon kyunki central user management, MFA aur offboarding aasaan hota hai.

🟡 **Q3. Pipeline/automation ke liye user password kyun nahi use karte?**
> API token use karte hain (revocable, scoped). Password plain script mein jaata hai. Credentials Jenkins Credentials store mein rakhte hain.

🔴 **Q4. Jenkins ko secure kaise rakhoge?** *(checklist answer)*
> Sign-up band, anonymous read band, role-based authorization, HTTPS (reverse proxy Nginx/ALB), plugins updated, controller par `0 executors`, agents ke liye alag credentials, secrets sirf Credentials store mein, Script Console access restricted, CSRF ON, audit log plugin, regular backup `JENKINS_HOME`.

🧨 **Q5. Initial admin password kahan hota hai aur kyun?** `/var/lib/jenkins/secrets/initialAdminPassword`; first-time unlock ke liye, taaki koi anjaan bina server access ke setup na kar sake.

## 4.3 Authorization setup (**"kya kar sakte ho?"**): Dev (Execute), QA (Execute), DevOps (All)

**Authorization strategies:**

| Strategy | Detail |
|---|---|
| Anyone can do anything | **Unsafe**, sirf test |
| Logged-in users can do anything | Thoda better, par sab admin |
| **Matrix-based security** | User/group ko permissions ki grid |
| **Project-based Matrix** | Matrix + har job par alag permissions |
| **Role-Based Strategy (plugin)** | **Roles** banao (global / project / agent), users/groups ko assign. Sprint-3 ke liye best |

**Role plan (backlog ke hisaab se):**

| Role | Permissions | Matlab |
|---|---|---|
| **Dev** | Overall/Read, Job/Read, **Job/Build** (Execute) | Build chala sakta hai, config nahi badal sakta |
| **QA** | Overall/Read, Job/Read, **Job/Build** | Same, Dev jaisa execute-only |
| **DevOps** | **Overall/Administer** (All) | Sab kuch |

> **"Execute" ka matlab** yahan: build trigger karna (`Job/Build`). Config (`Job/Configure`), delete, credentials access nahi.

**Role-Based Strategy (RBAC) plugin ke concepts**

| Type | Kaam |
|---|---|
| **Global roles** | Poore Jenkins par (admin, dev, qa) |
| **Item roles** | Jobs par, **regex pattern** se (`^employee-.*`) |
| **Agent roles** | Nodes par |

```text
Manage Jenkins → Security → Authorization = "Role-Based Strategy"
Manage Jenkins → Manage and Assign Roles → Manage Roles   (role + permissions)
                                         → Assign Roles   (user/group → role)
```

**Common permissions:** `Overall/Administer`, `Overall/Read`, `Job/Read`, `Job/Build`, `Job/Configure`, `Job/Create`, `Job/Delete`, `Job/Cancel`, `Job/Workspace`, `Credentials/View`, `Agent/Build`, `Run/Replay`.

**Demo script (reviewers ke liye):**
1. `dev1` se login → job dikhe, **Build Now** chale, **Configure** na dikhe.
2. `qa1` se login → same behaviour.
3. `devops1` se login → configure/delete/credentials/plugins sab access.
4. Anonymous → kuch nahi.

**Interview Q&A**

🟡 **Q6. Role-based authorization kaise implement kiya?**
> Role-Based Authorization Strategy plugin install, Authorization strategy usko set, Manage Roles mein `dev`, `qa`, `devops` global roles banaye (dev/qa: Overall/Read + Job/Read + Job/Build; devops: Administer), phir Assign Roles se users/groups map kiye. Job-level restriction ke liye item roles regex pattern ke saath.

🔴 **Q7. Dev ko sirf apne project ki job par build ka access dena ho toh?**
> **Item roles** + regex (`^payments-.*`) banao, Dev group ko us item role se assign karo. Global role mein sirf Overall/Read.

🟡 **Q8. Matrix-based aur Role-based mein farak?**
> Matrix mein har user ko permission ki grid manually; user zyada ho toh manage mushkil. Role-based mein role ek baar define, bahut users ko assign (maintainable, audit-friendly).

🧨 **Q9. Dev ko Job/Build diya par credentials/secrets kaise safe rahe?** `Credentials/View` aur `Job/Configure` mat do; secrets Credentials binding se pipeline mein mask hote hain; pipeline code PR review se aata hai (Jenkinsfile repo mein, protected branch).

🧨 **Q10. Admin account se daily kaam kyun nahi karna?** Least privilege; galti ya compromise ka blast radius badhta hai; named users + audit.

## 4.4 Plugins installation: **saare possible tareeke** (backlog ka point)

| # | Method | Kaise | Kab use |
|---|---|---|---|
| 1 | **UI: Plugin Manager** | Manage Jenkins → Plugins → Available → Install | Ad-hoc, chhote setups |
| 2 | **Plugin Installation Manager Tool (CLI)** | `jenkins-plugin-cli --plugins git workflow-aggregator` ya `-f plugins.txt` | **Automation, Docker images, Ansible** (recommended) |
| 3 | **Jenkins CLI** | `java -jar jenkins-cli.jar -s http://jenkins:8080 -auth user:token install-plugin <name>` | Scripts se remote install |
| 4 | **Manual upload (.hpi/.jpi)** | Plugins → Advanced → Deploy Plugin, ya file `$JENKINS_HOME/plugins/` mein copy + restart | **Air-gapped / offline** |
| 5 | **Groovy Script Console** | `Jenkins.instance.updateCenter ... install` script | Quick admin automation (careful) |
| 6 | **Ansible** `community.general.jenkins_plugin` module | Playbook task | **Configuration-as-code**, repeatable |
| 7 | **Docker image (baked)** | `FROM jenkins/jenkins` + `jenkins-plugin-cli -f plugins.txt` | Immutable Jenkins image |
| 8 | **Legacy** `install-plugins.sh` | Docker official image ka purana script | Deprecated, ab `jenkins-plugin-cli` |

**`plugins.txt` example:**
```text
git:latest
workflow-aggregator:latest
credentials-binding:latest
role-strategy:latest
sonar:latest
slack:latest
email-ext:latest
configuration-as-code:latest
timestamper:latest
ws-cleanup:latest
htmlpublisher:latest
pipeline-utility-steps:latest
warnings-ng:latest
```
> Production mein **versions pin** karo (`git:5.2.1`), `latest` repeatable build nahi deta.

**Ansible se plugin install:**
```yaml
- name: Install Jenkins plugins
  community.general.jenkins_plugin:
    name: "{{ item }}"
    state: present
    url: "http://localhost:8080"
    url_username: "{{ jenkins_admin_user }}"
    url_password: "{{ jenkins_admin_password }}"
    updates_expiration: 86400
  loop: "{{ jenkins_plugins }}"
  notify: Restart Jenkins
```

**"Validate list of major plugins" (design doc se):** Git, Pipeline (workflow-aggregator), Credentials + Credentials Binding, Role-based Authorization Strategy, SonarQube Scanner, Slack Notification, Email Extension, Docker Pipeline (agar Docker use ho), Pipeline Utility Steps, HTML Publisher, Workspace Cleanup, Timestamper, JaCoCo/Warnings NG, Configuration as Code, Job DSL, Blue Ocean (optional).

**Interview Q&A**

🟡 **Q11. Plugin install karne ke saare tareeke batao.** *(upar ki table 8 tareeke: UI, plugin-cli, Jenkins CLI, manual hpi, script console, Ansible, baked Docker image, legacy script.)*

🔴 **Q12. Production mein kaunsa tareeka aur kyun?**
> `jenkins-plugin-cli` ya Ansible `jenkins_plugin` se **pinned versions** ke saath, taaki setup repeatable ho, aur UI se random install na ho (drift). Plugins list Git mein.

🟡 **Q13. Plugin install ke baad restart kyun?** Kuch plugins class load karte hain jo hot-load nahi hote; `Restart Jenkins when no jobs running` / handler se safe restart.

🧨 **Q14. Plugin dependencies ka kya hota hai?** Plugin manager dependencies khud resolve karta hai; `jenkins-plugin-cli` bhi transitively install karta hai.

🛠️ **Q15. Plugin update ke baad Jenkins start nahi ho raha.** Logs (`journalctl -u jenkins`), kharab plugin ko `$JENKINS_HOME/plugins` se `.jpi` hata ke / `.bak` se purana version restore, safe-restart; isliye update se pehle **backup** aur staging mein test.

## 4.5 Configuration ko Ansible se manage karna (backlog ka sawal)

> **"How can configurations be managed for Jenkins via Ansible?"**

**3 layers:**

| Layer | Tool | Kya manage hota hai |
|---|---|---|
| 1. **Install/Service** | Ansible role | Java, Jenkins repo/key, package, systemd override, ports |
| 2. **Plugins** | `jenkins_plugin` / `jenkins-plugin-cli` | Plugins list |
| 3. **Jenkins config** | **JCasC** (Configuration as Code) `jenkins.yaml` + Ansible template | Security realm, roles, credentials, tools, Slack/email settings, jobs (Job DSL) |

**JCasC example (`jenkins.yaml`):**
```yaml
jenkins:
  systemMessage: "Managed by Ansible + JCasC"
  numExecutors: 0                       # controller par build nahi
  securityRealm:
    local:
      allowsSignup: false
      users:
        - id: "admin"
          password: "${JENKINS_ADMIN_PASSWORD}"     # env/Vault se
  authorizationStrategy:
    roleBased:
      roles:
        global:
          - name: "devops"
            permissions: ["Overall/Administer"]
            entries: [{ user: "admin" }]
          - name: "dev"
            permissions: ["Overall/Read", "Job/Read", "Job/Build"]
            entries: [{ group: "dev" }]
          - name: "qa"
            permissions: ["Overall/Read", "Job/Read", "Job/Build"]
            entries: [{ group: "qa" }]
unclassified:
  location:
    url: "https://jenkins.example.com/"
```
Jenkins ko batane ke liye: env var `CASC_JENKINS_CONFIG=/var/lib/jenkins/casc/jenkins.yaml` (systemd override mein).

**Ansible role ka structure (Jenkins):**
```text
roles/jenkins/
├── defaults/main.yml        # jenkins_port, jenkins_java_opts, jenkins_plugins (list), admin user
├── vars/main.yml
├── tasks/
│   ├── main.yml             # include_tasks sab
│   ├── install.yml          # Java 17, repo key + repo, package jenkins
│   ├── service.yml          # systemd override, enable --now
│   ├── plugins.yml          # jenkins_plugin loop
│   └── casc.yml             # template jenkins.yaml → /var/lib/jenkins/casc/
├── templates/
│   ├── jenkins.yaml.j2      # JCasC
│   └── override.conf.j2     # systemd Environment (JAVA_OPTS, CASC_JENKINS_CONFIG)
├── handlers/main.yml        # Restart Jenkins
├── meta/main.yml
└── README.md
```

**Install tasks (Ubuntu, concept):**
```yaml
- name: Jenkins repo key
  ansible.builtin.get_url:
    url: https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key
    dest: /usr/share/keyrings/jenkins-keyring.asc
- name: Jenkins repo
  ansible.builtin.apt_repository:
    repo: "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/"
    state: present
- name: Install Java and Jenkins
  ansible.builtin.apt:
    name: ["fontconfig", "openjdk-17-jre", "jenkins"]
    state: present
    update_cache: true
- name: Start and enable Jenkins
  ansible.builtin.service: { name: jenkins, state: started, enabled: true }
- name: Wait for Jenkins
  ansible.builtin.uri:
    url: "http://localhost:8080/login"
    status_code: 200
  register: r
  until: r.status == 200
  retries: 30
  delay: 5
```

**Playbook (entry point):**
```yaml
- name: Setup Jenkins
  hosts: jenkins
  become: true
  roles:
    - jenkins
```

**Role vs Playbook (ticket ke do alag sub-tasks):** **Playbook** = kis hosts par kaunse roles/tasks chalane hain (orchestration). **Role** = reusable, structured package (tasks/handlers/templates/defaults). Playbook role ko call karta hai (Sprint-0 §15).

**Secrets:** admin password/tokens **Ansible Vault** (`ansible-vault encrypt_string`) ya Jenkins credentials mein; Git mein plain nahi.

**Interview Q&A**

🟡 **Q16. Jenkins config Ansible se kaise manage karoge?**
> Teen layer: Ansible role se install + systemd; plugins `jenkins_plugin`/`plugin-cli` se (pinned); aur config **JCasC** (`jenkins.yaml`) jo Ansible template se deploy hota hai. Sab Git mein, isliye repeatable aur reviewable.

🟡 **Q17. JCasC kya hai aur fayda?**
> Configuration as Code plugin: Jenkins ki configuration YAML mein. UI click-ops ki jagah version control, drift nahi, DR mein jaldi rebuild.

🔴 **Q18. JCasC plugin install karta hai?**
> Nahi. JCasC sirf installed plugins ko configure karta hai; plugins alag se install karne padte hain.

🟡 **Q19. Idempotency kaise ensure ki?**
> `state: present` wale modules, `template` (sirf change par update), handlers (sirf change par restart). Dobara run par `changed=0` hona chahiye.

🧨 **Q20. Ansible se Jenkins job configure karna ho toh?** JCasC mein `jobs:` + **Job DSL** script, ya seed job, ya Jenkins ke REST API/`community.general.jenkins_job` module; pipeline jobs Multibranch (Jenkinsfile repo se).

🛠️ **Q21. Ansible role chalane ke baad Jenkins UI par 403/blank / login nahi.** JCasC YAML syntax error (logs mein `ConfiguratorException`), `CASC_JENKINS_CONFIG` path, permissions on file (owner `jenkins`), ya security realm galat. `journalctl -u jenkins -n 100`.

---

# 5. Pipeline Styles aur Stage Execution Flows

> Backlog line: **"Explore on the pipeline stage execution flows"** + **"All the resources should be optimally used"**.

## 5.1 Declarative vs Scripted vs Shared Library

| | **Declarative** | **Scripted** | **Shared Library** |
|---|---|---|---|
| Syntax | `pipeline { ... }` (structured, opinionated) | `node { ... }` (full Groovy) | Reusable Groovy (`vars/`, `src/`), Jenkinsfile se call |
| Learning curve | Aasaan | Zyada | Zyada (Groovy + design) |
| Flexibility | Limited (`script {}` escape hatch) | **Maximum** | Maximum + reusable |
| Validation | Run se pehle syntax validate hota hai | Runtime par error | Runtime |
| Built-in features | `options`, `post`, `when`, `parallel`, `input`, `matrix`, `environment` | Khud likhna padta hai (`try/catch/finally`) | - |
| Error handling | `post { failure {} }` | `try/catch/finally` | Library mein centralize |
| Reuse | Weak (copy-paste) | Weak | **Strong (DRY)** |
| Best for | Standard CI/CD | Complex dynamic logic | Org-wide standardization |

**Same pipeline teeno styles mein (mini example):**

*Declarative:*
```groovy
pipeline {
    agent { label 'linux' }
    options { timestamps(); timeout(time: 30, unit: 'MINUTES'); disableConcurrentBuilds() }
    stages {
        stage('Checkout') { steps { checkout scm } }
        stage('Build')    { steps { sh 'mvn -B clean package -DskipTests' } }
        stage('Test')     { steps { sh 'mvn -B test' } post { always { junit '**/target/surefire-reports/*.xml' } } }
    }
    post {
        failure { echo "Build failed" }
        always  { cleanWs() }
    }
}
```

*Scripted:*
```groovy
node('linux') {
    try {
        stage('Checkout') { checkout scm }
        stage('Build')    { sh 'mvn -B clean package -DskipTests' }
        stage('Test') {
            sh 'mvn -B test'
            junit '**/target/surefire-reports/*.xml'
        }
    } catch (err) {
        currentBuild.result = 'FAILURE'
        throw err
    } finally {
        cleanWs()
    }
}
```

*Shared Library (Jenkinsfile patla, logic library mein):*
```groovy
@Library('Shared_Library@main') _
javaCI(javaVersion: '17', sonarProject: 'salary-api', slackChannel: '#ci')
```
```groovy
// vars/javaCI.groovy
def call(Map cfg = [:]) {
    node('linux') {
        try {
            stage('Checkout') { checkout scm }
            stage('Build')    { sh 'mvn -B clean package -DskipTests' }
            stage('Test')     { sh 'mvn -B test'; junit '**/target/surefire-reports/*.xml' }
        } catch (e) {
            currentBuild.result = 'FAILURE'; throw e
        } finally {
            notifyPipeline(status: currentBuild.currentResult)
            cleanWs()
        }
    }
}
```

## 5.2 Stage execution flow (kaise chalta hai)

```text
Pipeline start
   │
   ├─ options / triggers / parameters / environment evaluate
   ├─ agent allocate (executor mile tak queue mein wait)
   │
   ├─ stage 1 → steps → (success) ─┐
   ├─ stage 2 (when: false → SKIPPED) │   sequential: ek ke baad ek
   ├─ stage 3 { parallel: A | B | C } ─┤   parallel: sab saath, failFast se pehla fail → baaki abort
   │      (failure) → baaki stages SKIP
   │
   └─ post conditions: always → changed → fixed/regression → success|failure|unstable|aborted → cleanup
```

| Concept | Detail |
|---|---|
| **Sequential** | Default; fail hone par agle stages skip (jab tak `catchError`) |
| **`when`** | Condition par stage run/skip: `branch 'main'`, `expression { }`, `changeRequest()`, `not`, `anyOf` |
| **`parallel`** | Independent stages saath (scans); `failFast true` |
| **`post`** | `always`, `success`, `failure`, `unstable`, `aborted`, `changed`, `fixed`, `regression`, `cleanup` |
| **Build result states** | `SUCCESS`, `UNSTABLE` (tests fail / quality warn), `FAILURE`, `ABORTED`, `NOT_BUILT` |
| **`catchError`** | Stage fail ho par bhi pipeline chale: `catchError(buildResult: 'SUCCESS', stageResult: 'UNSTABLE') { ... }` |
| **`unstable('msg')`** | Build ko UNSTABLE mark karo |
| **`input`** | Manual approval (agent hold na ho isliye `agent none` pehle) |
| **`timeout`/`retry`** | Hang aur flaky steps ke liye |

**Generic CI ka recommended stage order (fail-fast):**
```text
Checkout → Commit Sign-off → Credential Scan → Build/Compile → Unit Test + Coverage
  → Static Analysis (Sonar) → Quality Gate → Bugs Analysis → Dependency Scan → Licence Scan
  → Package/Artifact → (Deploy to test) → DAST → AMI → Notify
```
**Kyun ye order?** Sasti aur fast checks pehle (sign-off, secrets, compile) taaki bekar build jaldi fail ho. Mehngi cheezein (DAST, AMI) baad mein, jab tak sab pass ho. **DAST ko running application chahiye**, isliye deploy ke baad.

## 5.3 Parallel stages example (resource-efficient)

```groovy
stage('Security & Quality Scans') {
    failFast true
    parallel {
        stage('Sonar')      { steps { sh './scripts/sonar.sh' } }
        stage('Dependency') { steps { sh './scripts/dep-scan.sh' } }
        stage('Licence')    { steps { sh './scripts/licence.sh' } }
    }
}
```
> **Dhyan:** parallel stages agar same agent par hon toh executors/CPU/RAM badhta hai; agent size aur executor count dekh ke parallelize karo.

## 5.4 "All the resources should be optimally used" (answer checklist)

| Technique | Fayda |
|---|---|
| **`agent none` + stage-level agents**, `input` ke dauraan executor hold nahi | Executor/agent free rehta hai |
| **`options { timeout }`** | Hung build executor nahi rokta |
| **`disableConcurrentBuilds()`** | Same job ke duplicate builds resource waste nahi |
| **`buildDiscarder(logRotator(numToKeepStr: '10'))`** | Disk save |
| **`cleanWs()` in post** | Workspace disk bharne se bachao |
| **Shallow checkout** (`depth: 1`) / lightweight | Fast, kam network/disk |
| **Caching**: `~/.m2`, `~/.npm`, `~/.cache/pip`, Go mod cache | Dependencies baar-baar download nahi |
| **`parallel`** independent scans | Pipeline time kam |
| **`stash/unstash`** | Build artifact ek stage se doosre agent tak, rebuild nahi |
| **Right-size agents** (label-based) | Chhota job bade agent par nahi |
| **Tools workspace mein download + cache** (binary pin) | Agent par pre-install ki zaroorat nahi, par har run download na ho |
| **`when`** se unnecessary stages skip (jaise PR par AMI nahi) | Compute kam |
| **Fail fast** (sasta check pehle) | Mehngi stages bachti hain |
| **Ephemeral/dynamic agents** (EC2 plugin, jab zaroorat ho) | Idle cost kam |

**Interview Q&A**

🟢 **Q22. Declarative aur Scripted pipeline mein farak?**
> Declarative structured aur validate hoti hai (readable, `post`, `when`, `options` built-in). Scripted pure Groovy hai (flexible par complex, error handling khud). Declarative recommended jab tak complex logic ki zaroorat na ho.

🟡 **Q23. Shared Library kyun? `vars` aur `src` mein farak?** (Sprint-0 §16) `vars` = global steps (`call()`), `src` = classes. Kai pipelines ka same code ek jagah.

🟡 **Q24. Stage fail hone par pipeline aage kaise badhaoge?**
> `catchError(buildResult: 'UNSTABLE', stageResult: 'FAILURE')` ya scripted mein `try/catch`; dhyaan: security scan jaise stages mein policy decide karo (fail ya unstable).

🟡 **Q25. `post` block ke conditions batao.** `always, success, failure, unstable, aborted, changed, fixed, regression, cleanup`. `cleanup` sabke baad chalta hai (workspace saaf).

🔴 **Q26. Declarative mein "failed stage ka naam" notification ke liye kaise pakdoge?**
> Declarative mein direct nahi milta. Har stage ke `post { failure { script { env.FAILED_STAGE = env.STAGE_NAME } } }` ya Shared Library wrapper `runStage(name) { ... }` jo try/catch karke naam save kare. Scripted mein `catch` mein stage ka naam variable mein rakhte hain.

🔴 **Q27. CPS aur `@NonCPS` kya hai?**
> Pipeline Groovy **CPS (Continuation Passing Style)** mein chalti hai taaki Jenkins restart ke baad bhi resume ho sake. Kuch Groovy operations (jaise `.collect`, non-serializable objects) CPS mein problem karte hain; unke liye `@NonCPS` method, par usme pipeline steps (`sh`, `echo`) nahi chal sakte. Classes `Serializable` honi chahiye.

🔴 **Q28. Declarative pipeline ke `agent none` ka fayda?**
> Top-level par agent hold nahi hota; `input` ya lambe wait mein executor khaali; har stage apna agent le.

🧨 **Q29. Multibranch pipeline kya hai?** Repo ki har branch/PR ke liye automatically job banata hai (Jenkinsfile dhundh ke). Branch-wise `when { branch 'main' }`.

🧨 **Q30. Webhook vs Poll SCM?** Webhook GitHub se push par turant trigger (efficient). Poll SCM Jenkins periodically check karta hai (resource waste, delay). Webhook preferred.

🛠️ **Q31. Pipeline queue mein atka hai ("Waiting for next available executor").** Label match karne wala agent offline/busy, executors kam; agent status, label spelling, executors badhao, ya stuck builds abort.

🛠️ **Q32. `groovy.lang.MissingPropertyException`/`NotSerializableException` aa raha hai.** Variable scope ya non-serializable object CPS mein; `@NonCPS` ya object ko local scope mein rakho/`Serializable` banao.

---
# 6. Generic CI Checks: Cred Scanning, Licence Scanning, Notification, AMI, Commit Sign-off

> Ye 5 checks **har pipeline** (Declarative, Scripted, Shared Library, aur har language) mein common hain. Isliye interview mein sabse zyada yahin se sawal aate hain.

## 6.1 ⭐ Credential (Secret) Scanning

**Kya:** Code/git history mein hardcoded **secrets** (API keys, passwords, tokens, private keys, AWS keys) dhundna, **merge/deploy se pehle**.

**Kyun:** Ek baar secret Git mein gaya toh history mein rehta hai; leak = breach. "Shift-left security."

| Tool | Detail |
|---|---|
| **Gitleaks** | Fast, regex + entropy rules, Go binary, git history + working dir |
| **TruffleHog** | Secrets ko **verify** bhi karta hai (kya key live hai), `--only-verified` |
| **detect-secrets** (Yelp) | Baseline file approach, pre-commit |
| **git-secrets** (AWS) | AWS-focused pre-commit hook |
| **Trivy** (`--scanners secret`) | Filesystem secrets bhi |

**Commands:**
```bash
# Gitleaks (working tree + history)
gitleaks detect --source . --report-format json --report-path gitleaks-report.json --exit-code 1 --redact
# Sirf working directory
gitleaks detect --no-git --source .

# TruffleHog
trufflehog git file://. --only-verified --fail --json > trufflehog.json

# detect-secrets
detect-secrets scan > .secrets.baseline
detect-secrets-hook --baseline .secrets.baseline $(git ls-files)
```
> Exit code: Gitleaks leak milne par non-zero (`--exit-code`) deta hai, isliye pipeline fail hoti hai. Gitleaks ke naye versions mein `gitleaks git` / `gitleaks dir` subcommands bhi hain; tumhare installed version ka `--help` dekho.

**Declarative stage example:**
```groovy
stage('Credential Scan') {
    steps {
        sh '''
            gitleaks detect --source . --report-format json --report-path gitleaks-report.json --exit-code 1 --redact
        '''
    }
    post { always { archiveArtifacts artifacts: 'gitleaks-report.json', allowEmptyArchive: true } }
}
```

**False positives:** `.gitleaksignore` (fingerprint), `.gitleaks.toml` mein `[allowlist]` (paths/regex), test fixtures ko exclude, baseline.

**Secret mil gaya toh (incident response):**
1. **Turant rotate/revoke** (key invalid karo), sirf history se hatana kaafi nahi.
2. Dekho kahin use hui (CloudTrail/logs).
3. Code se hatao, secrets manager/Jenkins credentials mein shift.
4. History clean: `git filter-repo` / BFG (team ko batao, force push).
5. Pre-commit hook + CI gate add.

**Jenkins mein apne secrets kaise handle:** `withCredentials([string(credentialsId:'x', variable:'TOKEN')]) { sh '...' }` (log mein masked), `environment { TOKEN = credentials('x') }`; shell mein `set +x`; kabhi `echo $TOKEN` nahi.

**Q&A**

🟢 **Q1. Credential scanning kya hai aur kyun?** Repo mein hardcoded secrets dhundna taaki leak se pehle pakde jayein.

🟡 **Q2. Pipeline mein kahan lagaoge?** **Bahut shuru mein** (checkout ke turant baad, sign-off ke saath), kyunki sasta aur fast hai, aur secret mil jaye toh baaki stages chalane ka matlab nahi.

🟡 **Q3. Gitleaks aur TruffleHog mein farak?** Gitleaks fast regex/entropy-based; TruffleHog candidate secrets ko **verify** karta hai (live hai ya nahi), jisse false positives kam. Dono ko combine kar sakte hain.

🔴 **Q4. Sirf latest commit scan karoge ya poori history?** Pehli baar **poori history** (purane leaks), phir CI mein sirf **PR ke commits range** (`--log-opts "origin/main..HEAD"`) taaki fast rahe.

🧨 **Q5. Secret commit ho gaya, revoke kar diya. Kya itna kaafi hai?** Revoke zaroori hai par history se bhi hatao, aur check karo kahin misuse hua kya; sabse badi baat **rotate**.

🧨 **Q6. False positives bahut aa rahe hain, team scan ignore karne lagi.** Allowlist tune karo (paths/regex/fingerprints), rules refine, baseline; `--only-verified` (TruffleHog); noise kam nahi hui toh tool ki credibility khatam.

🛠️ **Q7. Pipeline fail hui "leak found" par par secret test ka dummy hai.** `.gitleaks.toml` allowlist ya inline `# gitleaks:allow`; real secret ho toh rotate.

## 6.2 ⭐ Licence Scanning

**Kya:** Project ki **dependencies ke open-source licences** identify karna aur policy se compare karna (legal/compliance).

**Kyun:** **Copyleft** licences (GPL, AGPL) ke obligations proprietary code par lag sakte hain (source disclose). **Permissive** (MIT, Apache-2.0, BSD) safe. Unknown/no-licence = risk.

| Category | Examples | Risk |
|---|---|---|
| Permissive | MIT, Apache-2.0, BSD-2/3, ISC | Low |
| Weak copyleft | LGPL, MPL-2.0, EPL | Medium (linking conditions) |
| Strong copyleft | GPL-2/3, **AGPL** (network use) | High (proprietary ke liye) |
| Unknown / proprietary | - | Review |

| Tool | Use |
|---|---|
| **Trivy** (`--scanners license`) | Multi-language, ek hi binary (tumhari library yahi use karti hai) |
| `license-checker` | npm packages |
| `pip-licenses` | Python |
| `go-licenses` | Go (`go-licenses check ./... --allowed_licenses=MIT,Apache-2.0,BSD-3-Clause`) |
| `license-maven-plugin` | Maven (`mvn license:aggregate-third-party-report`) |
| ScanCode, FOSSA, Black Duck | Enterprise/deep scan |

```bash
trivy fs --scanners license --severity HIGH,CRITICAL --exit-code 1 .
trivy fs --scanners license --license-full --format json -o licence-report.json .
npx license-checker --summary --failOn "GPL;AGPL"
pip-licenses --format=markdown
```
**SBOM (🆕 related):** Software Bill of Materials (CycloneDX/SPDX): `trivy fs --format cyclonedx -o sbom.json .`

### ⭐ Shared Library implementation (tumhara ticket: `vars` se, Trivy binary workspace mein)

```groovy
// vars/licenceScan.groovy
def call(Map cfg = [:]) {
    String ver      = cfg.trivyVersion ?: '0.57.1'          // ✏️ version pin
    String severity = cfg.severity     ?: 'HIGH,CRITICAL'
    String bin      = "${env.WORKSPACE}/.tools/trivy"

    sh """
        set -e
        mkdir -p "${env.WORKSPACE}/.tools"
        if [ ! -x "${bin}" ]; then
            curl -sSL -o /tmp/trivy.tgz \\
              https://github.com/aquasecurity/trivy/releases/download/v${ver}/trivy_${ver}_Linux-64bit.tar.gz
            tar -xzf /tmp/trivy.tgz -C "${env.WORKSPACE}/.tools" trivy
        fi
        "${bin}" fs --scanners license --severity ${severity} \\
            --format json --output licence-report.json .
        "${bin}" fs --scanners license --severity ${severity} --exit-code ${cfg.failOnFinding ? 1 : 0} .
    """
    archiveArtifacts artifacts: 'licence-report.json', allowEmptyArchive: true
}
```
Jenkinsfile:
```groovy
@Library('Shared_Library@main') _
pipeline {
    agent any
    stages {
        stage('Checkout')      { steps { checkout scm } }
        stage('Licence Scan')  { steps { licenceScan(severity: 'HIGH,CRITICAL', failOnFinding: true) } }
    }
}
```
> ✏️ Trivy ka asset naam/version tumhare use kiye hue ke hisaab se rakho. ARM agent ho toh `Linux-ARM64` asset (Graviton ke saath important, §16).

**Design decisions jo explain kar sakte ho:**

| Decision | Reason |
|---|---|
| Binary workspace mein download (Docker nahi) | Agent par install/sudo/Docker ki zaroorat nahi, portable |
| **Version pin** | Repeatable builds |
| Checksum verify (`sha256sum -c`) | Supply-chain safety (🆕 improvement) |
| Cache tools dir / Trivy cache (`--cache-dir`) | Har run mein download/DB update se bachao |
| Library sirf scanning logic; **Jenkinsfile khud checkout** | Separation of concerns; library repo-agnostic |
| `failOnFinding` parameter | Different repos ki different policy |
| Report archive | Audit trail |

**Q&A**

🟢 **Q8. Licence scanning kyun?** Legal risk (GPL/AGPL obligations), compliance, audit.

🟡 **Q9. Copyleft aur permissive mein farak?** Permissive (MIT/Apache) bahut freedom; copyleft (GPL) derivative work ko bhi same licence mein open karne ki shart.

🟡 **Q10. Tumne Trivy kyun chuna?** Ek hi binary se vulnerabilities + secrets + licences + SBOM, multi-language, CI-friendly exit codes.

🔴 **Q11. Library mein tool agent par kaise available karaya?** Workspace mein release binary download (pinned version), execute, Docker/installation nahi. Improvement: checksum verify aur cache.

🔴 **Q12. Library ko alag-alag languages ke liye kaise reusable banaya?** `trivy fs` filesystem/manifest-based hai (package-lock, go.mod, pom.xml, requirements.txt), isliye language-agnostic; policy `Map` parameters se.

🧨 **Q13. Library change karne se saare pipelines break ho sakti hain, kaise bachoge?** Library ko **tag** (`@v1.2.0`) se pin, `main` par PR review, backward-compatible parameters, test pipeline.

🧨 **Q14. AGPL dependency mil gayi toh?** Legal/security team ko escalate, alternative library, ya use ko isolate karo; build ko policy ke hisaab se fail/unstable.

🛠️ **Q15. Trivy download fail ho raha hai (proxy/network).** Proxy env vars, ya internal artifact repo se mirror, ya agent image mein pre-install; GitHub rate-limit ke liye cached binary.

## 6.3 Notification (Slack + Email)

**Kya:** Build result ki jaankari team ko (Slack/email/Teams), **kya fail hua aur kyun**.

**Useful content:** triggered by, job name, build number, **status**, **failed stage**, **failure reason**, console link, HTML report link, branch/commit, CI check summary, dependency vulnerabilities table; **colour by status** (green/red/yellow).

| Channel | Jenkins tareeka |
|---|---|
| **Slack** | *Slack Notification plugin*: `slackSend(channel:'#ci', color:'danger', message:'...')`; ya webhook + `curl` (webhook URL **Credentials (secret text)** mein) |
| **Email** | `mail to:, subject:, body:` (simple), ya **Email Extension** plugin `emailext(to:, subject:, body:, mimeType:'text/html', attachLog: true)`; SMTP Manage Jenkins → System mein |
| **MS Teams / Others** | Webhook plugin/curl |

```groovy
// vars/notifyPipeline.groovy (concept)
def call(Map cfg = [:]) {
    String status = cfg.status ?: currentBuild.currentResult
    String color  = [SUCCESS:'good', UNSTABLE:'warning', FAILURE:'danger'].get(status, '#808080')
    String msg = """*${status}* | Job: ${env.JOB_NAME} #${env.BUILD_NUMBER}
Triggered by: ${cfg.triggeredBy ?: 'SCM/Manual'} | Failed stage: ${cfg.failedStage ?: '-'}
Reason: ${cfg.reason ?: '-'}
Console: ${env.BUILD_URL}console | Report: ${env.BUILD_URL}HTML_Report/"""
    slackSend(channel: cfg.channel ?: '#ci', color: color, message: msg)
    emailext(
        to: cfg.to, subject: "[${status}] ${env.JOB_NAME} #${env.BUILD_NUMBER}",
        mimeType: 'text/html', body: cfg.htmlBody ?: msg.replace('\n', '<br>')
    )
}
```
Use (declarative `post`):
```groovy
post {
    failure { notifyPipeline(status: 'FAILURE', failedStage: env.FAILED_STAGE, reason: 'See console', to: 'team@example.com') }
    success { notifyPipeline(status: 'SUCCESS', to: 'team@example.com') }
}
```
**HTML report publish:** *HTML Publisher* plugin `publishHTML(target: [reportDir:'reports', reportFiles:'index.html', reportName:'HTML Report'])`.

**Q&A**

🟡 **Q16. Notification kaise implement ki? Shared library mein kyun?** Slack + email ek function `notifyPipeline` mein; saare Jenkinsfiles sirf ek call karte hain, format ek jagah maintain.

🔴 **Q17. Failed stage ka naam kaise capture karte ho?** (§5 Q26) Declarative mein har stage ke `post failure` mein `env.FAILED_STAGE = env.STAGE_NAME`; scripted mein try/catch ya library wrapper.

🟡 **Q18. Slack webhook URL kahan rakhte ho?** Jenkins Credentials (Secret text), Git mein nahi.

🛠️ **Q19. Email nahi aa raha.** SMTP config (host/port/TLS/credentials) Manage Jenkins → System, Email Extension default recipients, spam, `post` block chal raha hai ya nahi, Jenkins logs; MailHog (dev) se test.

🧨 **Q20. Har build par notification bhejna sahi hai?** Noise se alert fatigue; failure + "fixed" (recovery) par bhejo, success selectively; `changed`/`fixed` conditions.

## 6.4 AMI (Packer se golden image bake)

**Kya:** CI ke baad **tested application ke saath ek AMI (Amazon Machine Image)** banana taaki ASG/launch template us **immutable image** se instances launch kare.

**Kyun:** Fast, consistent scale-out (boot par install nahi), rollback = purana AMI, "works on my machine" khatam.

```text
CI pass → artifact (jar/binary/build) → Packer: temp EC2 launch → provision (shell/Ansible) → AMI snapshot → tag → temp EC2 terminate → (launch template mein naya AMI)
```

**Packer template (HCL):**
```hcl
packer {
  required_plugins { amazon = { version = ">= 1.2.0", source = "github.com/hashicorp/amazon" } }
}
variable "app_version" { type = string }
source "amazon-ebs" "app" {
  region        = "ap-south-1"
  instance_type = "t3.small"
  ssh_username  = "ubuntu"
  ami_name      = "employee-api-${var.app_version}-{{timestamp}}"
  source_ami_filter {
    filters = { name = "ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*", virtualization-type = "hvm" }
    owners  = ["099720109477"]          # Canonical
    most_recent = true
  }
  tags = { Name = "employee-api", Version = var.app_version, BuiltBy = "jenkins" }
}
build {
  sources = ["source.amazon-ebs.app"]
  provisioner "shell" { inline = ["sudo apt-get update", "sudo apt-get install -y nginx"] }
  provisioner "file"  { source = "bin/employee-api", destination = "/tmp/employee-api" }
  provisioner "shell" { inline = ["sudo mv /tmp/employee-api /usr/local/bin/ && sudo chmod +x /usr/local/bin/employee-api"] }
}
```
```bash
packer init . && packer validate . && packer build -var "app_version=${BUILD_NUMBER}" .
```
**Pipeline stage:**
```groovy
stage('AMI Bake') {
    when { branch 'main' }                          // sirf main par (PR par nahi, cost)
    steps { sh 'packer build -var app_version=${BUILD_NUMBER} .' }
}
```
**Jenkins ke liye IAM:** instance profile/role ko EC2 `RunInstances`, `CreateImage`, `CreateTags`, `Describe*`, `TerminateInstances`, `CreateKeypair/SecurityGroup` (Packer temp) permissions (least privilege).

**Alternatives:** `aws ec2 create-image --instance-id ...`, EC2 Image Builder.
**Best practices:** AMI naming (`app-version-timestamp/commit`), tags, **encrypted EBS**, old AMIs + snapshots ka cleanup (cost), region copy, vulnerability scan.

**Q&A**

🟢 **Q21. AMI kya hai?** EC2 instance ka template (OS + software + config), jisse naye instances launch hote hain.

🟡 **Q22. AMI CI mein kyun bake karte ho?** Immutable infrastructure: tested artifact ke saath image, ASG tezi se scale, rollback aasaan.

🟡 **Q23. Packer kaise kaam karta hai?** Temp EC2 launch → provisioners (shell/Ansible) → AMI create → temp resources terminate.

🔴 **Q24. Har commit par AMI bake karoge?** Nahi; sirf `main`/release par (cost aur AMI sprawl). PR par sirf tests/scans.

🧨 **Q25. Old AMIs ka kya?** Lifecycle policy (Data Lifecycle Manager) ya script se purane AMI + snapshots deregister/delete, warna storage cost badhti hai.

🧨 **Q26. Golden AMI vs configuration at boot (user data/Ansible)?** Golden AMI fast + consistent par update ke liye re-bake; user-data flexible par slow aur drift ka risk. Mixed: base AMI + chhota user-data.

🛠️ **Q27. Packer build SSH timeout/auth fail.** Security group/subnet (public IP ya VPC connectivity), `ssh_username` AMI ke hisaab se (ubuntu/ec2-user), IAM permissions, `source_ami_filter` sahi.

## 6.5 Commit Sign-off

> Ticket naam "Commit Sign off" do cheezein ho sakti hain. Interview mein **dono** batao aur ticket ke hisaab se clarify karo.

| | **DCO Sign-off** (`Signed-off-by`) | **Signed commits** (cryptographic) |
|---|---|---|
| Kya | Commit message mein trailer: `Signed-off-by: Name <email>` (Developer Certificate of Origin ka declaration) | GPG/SSH/S-MIME signature se commit authentic |
| Command | `git commit -s -m "msg"` | `git commit -S -m "msg"` |
| Verify | message mein trailer check | `git verify-commit <sha>`, `git log --show-signature`, GitHub "Verified" |
| Kaam | Legal/ownership declaration | Author identity proof (tamper-evident) |

**CI check (DCO):**
```bash
# PR ke saare commits mein Signed-off-by hai?
BASE=$(git merge-base origin/main HEAD)
for c in $(git rev-list ${BASE}..HEAD); do
  git show -s --format=%B $c | grep -qE '^Signed-off-by: .+ <.+@.+>$' \
    || { echo "Commit $c me Signed-off-by missing"; exit 1; }
done
```
**CI check (GPG signed):**
```bash
for c in $(git rev-list ${BASE}..HEAD); do
  git verify-commit $c || { echo "Unsigned commit: $c"; exit 1; }
done
```
**Enforce:** branch protection "Require signed commits", DCO GitHub App, pre-receive/commit-msg hook (`git config`/`commit-msg`).
**Setup GPG:** `gpg --full-generate-key` → `git config --global user.signingkey <KEYID>` → `git config --global commit.gpgsign true` → public key GitHub par add.

**Q&A**

🟡 **Q28. Commit sign-off kya hai aur kyun?** DCO: contributor declare karta hai ki code unka hai/contribute karne ka haq hai (`git commit -s`). Compliance aur accountability.

🟡 **Q29. `-s` aur `-S` mein farak?** `-s` = Signed-off-by trailer (text); `-S` = cryptographic GPG signature.

🔴 **Q30. Pipeline mein kaise enforce karoge?** PR ke commit range par trailer/`verify-commit` check, fail par build rok do; branch protection se bhi.

🧨 **Q31. Developer ke commit mein sign-off bhool gaya, kya karoge?** Last commit: `git commit --amend -s --no-edit`; kai commits: `git rebase --signoff main` phir `git push --force-with-lease` (apni feature branch par).

🧨 **Q32. Signed commit ka fayda?** Impersonation/commit spoofing se bachav; "Verified" badge; supply-chain security.

---

# 7. Shared Library Design (vars / src) aur Resource Optimization

> Sprint-0 §16 mein basics hain. Yahan **Sprint-3 ke interview angles**: CI functions ka design, `vars` vs `src`, testing, versioning.

## 7.1 Library structure (CI ke liye)

```text
Shared_Library/
├── vars/
│   ├── credScan.groovy        # call(Map) → secret scan
│   ├── licenceScan.groovy     # Trivy licence scan
│   ├── commitSignoff.groovy
│   ├── notifyPipeline.groovy  # Slack + email
│   ├── javaCI.groovy / reactCI.groovy / pythonCI.groovy / goCI.groovy   # orchestrators
│   └── amiBake.groovy
├── src/org/<company>/
│   ├── utils/        Shell.groovy, Report.groovy
│   ├── python/       PythonUnitTest.groovy   (class-based, "setup using src")
│   └── notify/       SlackMessage.groovy
├── resources/        scripts/*.sh, templates/email.html
└── test/             JenkinsPipelineUnit tests
```
> Backlog mein "setup using **vars**" aur kuch tickets mein "using **src**" (jaise Python unit testing) dono aaye. Dono ke patterns:

**`vars` pattern (simple step):**
```groovy
// vars/pythonUnitTest.groovy
def call(Map cfg = [:]) {
    String reqs = cfg.requirements ?: 'requirements.txt'
    sh """
        python3 -m venv .venv && . .venv/bin/activate
        pip install -r ${reqs} pytest pytest-cov
        pytest --junitxml=reports/junit.xml --cov=. --cov-report=xml:reports/coverage.xml --cov-fail-under=${cfg.minCoverage ?: 70}
    """
    junit 'reports/junit.xml'
}
```
**`src` pattern (class):**
```groovy
// src/org/company/python/PythonUnitTest.groovy
package org.company.python
class PythonUnitTest implements Serializable {
    def steps
    PythonUnitTest(steps) { this.steps = steps }
    void run(Map cfg = [:]) {
        steps.sh "python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt pytest pytest-cov && pytest --junitxml=reports/junit.xml"
        steps.junit 'reports/junit.xml'
    }
}
```
```groovy
// Jenkinsfile
@Library('Shared_Library@main') _
import org.company.python.PythonUnitTest
node { checkout scm; new PythonUnitTest(this).run() }
```

| `vars` | `src` |
|---|---|
| Seedha Jenkinsfile mein naam se call, simple | Import karke object banao, OOP, bada/complex logic |
| `call()` DSL-like | Class + `steps` object pass karna padta hai |
| Pipeline steps seedha | Steps `steps.` ke through |
| Documentation `.txt` | Unit-testable classes |
| Chhote reusable steps | Complex logic, helpers |

## 7.2 Library best practices (interview checklist)

- **Version pin** (`@v1.0.0`), `main` par direct production nahi
- Small single-purpose functions, `Map cfg` parameters, defaults
- **Secrets** sirf `withCredentials`, library mein hardcode nahi
- **Idempotent/safe** `sh` (quoting, `set -e`)
- Documentation (`vars/*.txt`, README, examples/)
- **Unit tests**: JenkinsPipelineUnit; ya ek test pipeline job
- Backward compatibility (naya parameter optional)
- `@NonCPS` sirf jahan zaroori
- Logging aur clear error messages (`error("...")`)
- Library PRs par code review + naming conventions

**Q&A**

🟡 **Q33. `vars` se setup kiya ya `src` se aur kyun?** (apne ticket ke hisaab se) "Simple reusable steps ke liye `vars` (`licenceScan`, `notifyPipeline`), aur complex/object-oriented ya testable logic ke liye `src` classes (jaise Python unit test)."

🔴 **Q34. Library ko test kaise karte ho?** JenkinsPipelineUnit (mock steps), ek sample Jenkinsfile se test branch par run, `@Library('lib@feature-branch')` se.

🔴 **Q35. Library ka version kaise manage karoge?** Git tags (semver), Jenkinsfile mein `@v1.2.0`; breaking change par major bump; default version `main` sirf dev ke liye.

🧨 **Q36. `src` class ke andar `sh` kaise call karte ho?** Pipeline ka `steps` (ya `this`) object constructor mein pass karte hain; class `Serializable` honi chahiye.

🧨 **Q37. Global library vs folder library, trusted/sandbox?** Global = trusted (sandbox ke bahar). Folder/Project level = sandboxed (kuch calls ke liye script approval).

🧨 **Q38. Ek library bug se 50 pipelines fail ho gayi, kaise bachoge?** Version pinning + staged rollout (pehle test pipelines), PR review, canary job, rollback (purana tag).

---
# 8. Language-wise CI: Java, React, Python, GoLang

> Har language ke liye 6 stages: **Code compilation (Python mein coverage), Static code analysis, Bugs analysis, Unit testing, DAST, Dependency scanning**. Pehle common concepts, phir language-wise tools/commands/pipeline snippets.

## 8.0 Common concepts (sab languages par lagu)

### Security testing ke types (⭐ interview favourite)

| Type | Full form | Kab | Kya dekhta hai | Example tool |
|---|---|---|---|---|
| **SAST** | Static Application Security Testing | Code likhte waqt (code run kiye bina) | Source code ke bugs/vulnerabilities | SonarQube, Semgrep, Bandit, gosec, SpotBugs |
| **DAST** | Dynamic Application Security Testing | **Running app** par (black-box) | Runtime vulnerabilities (XSS, SQLi, headers) | **OWASP ZAP**, Burp |
| **SCA** | Software Composition Analysis | Dependencies par | Known CVEs + licences | Trivy, OWASP Dependency-Check, npm audit, pip-audit, govulncheck |
| **IAST** | Interactive AST | Test chalte waqt agent se | App ke andar se | Contrast |
| **Secret scan** | - | Commit/CI | Hardcoded secrets | Gitleaks |

### Stage ka matlab

| Stage | Matlab | Typical tool (language ke hisaab se alag) |
|---|---|---|
| Code compilation | Code build hota hai ya nahi (syntax/type/dependency errors) | mvn compile, npm run build, `python -m compileall`, go build |
| Static code analysis | Code quality, style, code smells, complexity (code chalaye bina) | SonarQube, Checkstyle/PMD, ESLint, pylint/flake8, golangci-lint |
| **Bugs analysis** | Potential **bugs** (null deref, resource leak, logic errors) | SpotBugs, Sonar bugs, `go vet`/staticcheck, pylint errors/Bandit |
| Unit testing | Chhote tests + **coverage** | JUnit+JaCoCo, Jest, pytest+coverage, `go test -cover` |
| DAST | Running app par attack simulation | OWASP ZAP |
| Dependency scanning | Third-party libs ke CVEs | OWASP DC, npm audit, pip-audit, govulncheck, Trivy |

> **Static analysis vs Bugs analysis:** Static analysis broad hai (style + smells + bugs + security). Bugs analysis us mein se **correctness bugs** par focus karta hai. Practical mein dono ko alag stage banate hain taaki failure reason clear ho.

### DAST (OWASP ZAP) ka pattern, **Docker ke bina bhi**

```text
1. App build karo → background mein start karo (test port)
2. Health check par wait karo (app ready?)
3. ZAP scan chalao (baseline = passive, full = active attack)
4. Report archive karo (HTML/JSON)
5. App process kill karo (always, `post`/`finally`)
```
```bash
# App start + wait
nohup java -jar target/app.jar --server.port=18080 > app.log 2>&1 & echo $! > app.pid
for i in $(seq 1 30); do curl -sf http://localhost:18080/actuator/health && break || sleep 2; done

# ZAP (Docker ke saath)
docker run --rm -v $(pwd):/zap/wrk:rw ghcr.io/zaproxy/zaproxy:stable \
  zap-baseline.py -t http://host:18080 -r zap-report.html -J zap-report.json

# ZAP (Docker ke bina, tarball/installer se)
zap.sh -cmd -quickurl http://localhost:18080 -quickout $(pwd)/zap-report.html -quickprogress

kill $(cat app.pid) || true
```
| ZAP mode | Detail |
|---|---|
| **Baseline scan** | Passive; safe, fast (CI ke liye) |
| **Full scan** | Active attacks; slow, test env par hi (prod par kabhi nahi) |
| **API scan** | OpenAPI/Swagger definition se (`zap-api-scan.py -t openapi.json -f openapi`) |
| Authentication | Context/auth script ya header token |

**Dhyan:** DAST sirf **test/dev environment** par, production par nahi; false positives tune (rules ignore file); time-box (`-m`).

### Threshold policy (build kab fail?)
| Severity | Policy example |
|---|---|
| CRITICAL/HIGH vulns | Build **fail** |
| MEDIUM | **Unstable** + report |
| LOW/INFO | Report only |

## 8.1 Java (Maven)

| Stage | Command / Tool |
|---|---|
| Code compilation | `mvn -B clean compile` |
| Unit testing | `mvn -B test` (JUnit/Surefire) + **JaCoCo** coverage `mvn jacoco:report`; `junit '**/target/surefire-reports/*.xml'` |
| Static code analysis | **SonarQube** `mvn sonar:sonar -Dsonar.projectKey=... ` / `withSonarQubeEnv`; Checkstyle `mvn checkstyle:check`, PMD `mvn pmd:check` |
| Bugs analysis | **SpotBugs** `mvn spotbugs:check` (+ FindSecBugs plugin for security) |
| Dependency scanning | **OWASP Dependency-Check** `mvn org.owasp:dependency-check-maven:check` (NVD API key, DB update slow), Trivy `trivy fs .`, `mvn versions:display-dependency-updates` |
| DAST | ZAP (app jar background mein) |

**⭐ Java Scripted — Static code analysis (tumhara ticket):**
```groovy
node('linux') {
    try {
        stage('Checkout') { checkout scm }
        stage('Compile')  { sh 'mvn -B clean compile' }
        stage('Static Code Analysis') {
            withSonarQubeEnv('SonarQube') {                 // Manage Jenkins → System mein configured server
                sh 'mvn -B sonar:sonar -Dsonar.projectKey=salary-api'
            }
        }
        stage('Quality Gate') {
            timeout(time: 10, unit: 'MINUTES') { waitForQualityGate abortPipeline: true }
        }
    } catch (e) {
        currentBuild.result = 'FAILURE'; throw e
    } finally {
        cleanWs()
    }
}
```
> `waitForQualityGate` ke liye SonarQube mein **webhook** (`http://jenkins/sonarqube-webhook/`) hona chahiye (§9).

**Java Declarative (concept):** same stages `stage('...') { steps { sh '...' } }`; `tools { maven 'Maven-3.9'; jdk 'JDK17' }` (Global Tool Configuration).

**Java specifics:** JDK version (17 vs 21, Lombok issue Sprint-01 §6), `-DskipTests` sirf package stage mein, `~/.m2` cache, `-B` batch mode (colours/progress band, CI log clean).

**Q&A**

🟢 **Q1. Maven lifecycle mein `compile`, `test`, `package`, `verify` kab?** (Sprint-0 §4.6) CI mein `mvn clean verify` standard.

🟡 **Q2. Static analysis aur bugs analysis ke liye alag tools kyun?** Sonar broad quality; SpotBugs bytecode level par actual bug patterns (null deref, resource leaks). Alag stage = clear failure reason.

🟡 **Q3. JaCoCo kya karta hai?** Test coverage measure (line/branch). XML report Sonar ko import hota hai; Maven `jacoco:report`.

🔴 **Q4. OWASP Dependency-Check slow kyun hai aur kaise sudhaaro?** Har run NVD database download/update karta hai. **NVD API key**, DB ko cache/shared directory mein rakho (`-DdataDirectory`), ya Trivy jaisa tool (jyada fast DB).

🔴 **Q5. DAST Java Spring Boot app par kaise chalaoge?** Jar ko test port par background start, `/actuator/health` par wait, ZAP baseline, report archive, process kill in `finally`.

🧨 **Q6. Quality Gate fail hua par pipeline aage kyun nahi badhi?** `waitForQualityGate abortPipeline: true` ka intentional behaviour; quality gate = merge/deploy gate.

## 8.2 React (Node)

| Stage | Command / Tool |
|---|---|
| Code compilation | `npm ci` (lockfile se exact) + **`npm run build`** |
| Static code analysis | **ESLint** `npx eslint src --format json -o eslint.json`, **SonarScanner** (`sonar-scanner`) |
| Bugs analysis | ESLint (correctness rules, `eslint-plugin-react-hooks`), Sonar bugs |
| Unit testing | **Jest**: `CI=true npm test -- --coverage --watchAll=false` (+ `jest-junit`) |
| Dependency scanning | `npm audit --audit-level=high`, Trivy, OWASP DC, Snyk |
| DAST | Build serve karke (`npx serve -s build -l 3000` ya Nginx) ZAP baseline |

**⭐ React Declarative — Code compilation (tumhara ticket):**
```groovy
pipeline {
    agent { label 'linux' }
    options { timestamps(); timeout(time: 20, unit: 'MINUTES') }
    environment { CI = 'true' }                         // CRA/Jest ko non-interactive
    stages {
        stage('Checkout') { steps { checkout scm } }
        stage('Code Compilation') {
            steps {
                sh '''
                    node --version && npm --version
                    npm ci
                    NODE_OPTIONS=--openssl-legacy-provider npm run build
                '''
            }
            post { success { archiveArtifacts artifacts: 'build/**', fingerprint: true } }
        }
    }
    post { always { cleanWs() } }
}
```
> `NODE_OPTIONS=--openssl-legacy-provider` tab, jab purana webpack naye Node (17+) par chale (Sprint-01 §8). Node version **pin** (16.15.1) via `nvm`/NodeSource/`tools { nodejs 'Node16' }` (NodeJS plugin).

**⭐ React Scripted — Dependency scanning (tumhara ticket):**
```groovy
node('linux') {
    stage('Checkout') { checkout scm }
    stage('Dependency Scan') {
        sh 'npm ci'
        // JSON report + severity threshold
        int rc = sh(returnStatus: true, script: 'npm audit --audit-level=high --json > npm-audit.json')
        archiveArtifacts artifacts: 'npm-audit.json', allowEmptyArchive: true
        if (rc != 0) { unstable('High/Critical vulnerabilities found') }   // ya error() fail ke liye
    }
}
```
| `npm audit` | Detail |
|---|---|
| `--audit-level=high` | high/critical par non-zero exit |
| `--omit=dev` | Sirf production dependencies |
| `npm audit fix` | Auto-fix (semver-safe), `--force` risky (breaking) |
| Alternatives | `trivy fs .`, Snyk, OWASP Dependency-Check |

**Q&A**

🟡 **Q7. `npm install` aur `npm ci` mein farak, CI mein kaunsa?** `npm ci` lockfile se exact, clean, fast, deterministic; CI mein hamesha.

🟡 **Q8. React app ka "compile" kya hota hai?** `npm run build` JSX/ES6 ko transpile + bundle + minify karke static `build/` banata hai (Babel/webpack).

🔴 **Q9. `npm audit` ke false positives/dev dependencies ka kya karoge?** `--omit=dev`, advisory ko triage (reachable hai?), allowlist/`overrides`, ya Trivy/Snyk se cross-check; blind `--force` nahi.

🧨 **Q10. Build memory error `JavaScript heap out of memory`?** `NODE_OPTIONS=--max-old-space-size=4096`, agent RAM badhao.

🛠️ **Q11. `error:0308010C:digital envelope routines::unsupported`.** Node 17+ ke OpenSSL 3 ke saath purana webpack; `--openssl-legacy-provider` ya Node 16 use.

## 8.3 Python

| Stage | Command / Tool |
|---|---|
| Code compilation / syntax | `python -m compileall -q .`, `python -m py_compile` (Python mein "compile" = syntax/bytecode check) |
| **Code coverage** | `coverage run -m pytest` + `coverage xml`, ya `pytest --cov=. --cov-report=xml --cov-fail-under=80` |
| Static code analysis | **flake8**, **pylint**, `black --check`, `isort --check`, **mypy**, SonarScanner |
| Bugs / security analysis | **Bandit** `bandit -r . -f json -o bandit.json`, pylint error messages |
| Unit testing | **pytest** `pytest --junitxml=reports/junit.xml` |
| Dependency scanning | **pip-audit** `pip-audit -r requirements.txt`, `safety`, Trivy |
| DAST | Flask app gunicorn se background, ZAP baseline |

**Environment isolation (zaroori):** pipeline mein hamesha **venv** (ya Poetry env): `python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt`. System pip par nahi (PEP 668). Python version: Attendance 3.11 (pyenv) vs system 3.12 (Sprint-01 §4).

**⭐ Python Declarative — DAST (tumhara ticket):**
```groovy
pipeline {
    agent { label 'linux' }
    options { timeout(time: 30, unit: 'MINUTES') }
    stages {
        stage('Checkout') { steps { checkout scm } }
        stage('Install')  { steps { sh 'python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt gunicorn' } }
        stage('Start App') {
            steps {
                sh '''
                    . .venv/bin/activate
                    nohup gunicorn app:app -b 127.0.0.1:18081 > app.log 2>&1 & echo $! > app.pid
                    for i in $(seq 1 30); do curl -sf http://127.0.0.1:18081/api/v1/attendance/health && break || sleep 2; done
                '''
            }
        }
        stage('DAST (ZAP Baseline)') {
            steps {
                sh 'zap.sh -cmd -quickurl http://127.0.0.1:18081 -quickout "$WORKSPACE/zap-report.html" || true'
                publishHTML(target: [reportDir: '.', reportFiles: 'zap-report.html', reportName: 'ZAP Report', keepAll: true])
            }
        }
    }
    post {
        always { sh 'kill $(cat app.pid) 2>/dev/null || true'; archiveArtifacts artifacts: 'zap-report.html', allowEmptyArchive: true; cleanWs() }
    }
}
```
> `|| true` isliye ki ZAP findings par pipeline na tute; policy: report parse karke High par fail/unstable (decide karo). App ko `finally/post always` mein kill karna **zaroori** (warna port/process leak).

**⭐ Python Shared Library — Unit Testing (tumhara ticket):** upar §7.1 ka `pythonUnitTest` (vars) / `PythonUnitTest` (src) pattern.

**Python specifics:** `pytest` + `pytest-cov`; coverage threshold `--cov-fail-under`; Poetry projects mein `poetry install` + `poetry run pytest`; DB ki zaroorat ho toh tests mein mock/fixtures (SQLite/testcontainers), asli DB nahi.

**Q&A**

🟡 **Q12. Python mein "compilation" stage ka kya matlab?** Python interpreted hai, isliye syntax/import check (`compileall`), dependency install, aur lint se "build validity" verify karte hain.

🟡 **Q13. Coverage kaise measure aur enforce karte ho?** `pytest-cov`/`coverage`; XML Sonar/Jenkins ko; `--cov-fail-under=80` threshold.

🟡 **Q14. Bandit kya karta hai?** Python code ka SAST: hardcoded passwords, `eval`, weak crypto, `subprocess shell=True`, insecure deserialization jaise patterns.

🔴 **Q15. DAST ke liye Flask app ko pipeline mein kaise chalaya?** Gunicorn background mein test port par, health par wait, ZAP baseline, `post always` mein kill.

🔴 **Q16. Unit test mein DB/Redis chahiye toh?** Mock/fixtures ya in-memory (SQLite) ya test-container; unit test external service par depend nahi karna chahiye (integration test alag).

🧨 **Q17. `pip install` "externally-managed-environment".** Ubuntu 24.04 PEP 668; venv use karo.

## 8.4 GoLang

| Stage | Command / Tool |
|---|---|
| Code compilation | `go mod download` + **`go build ./...`** |
| Static code analysis | **`golangci-lint run`** (staticcheck, errcheck, gocritic aggregator), `gofmt -l .` (formatting), `go vet`, SonarScanner |
| **Bugs analysis** | **`go vet ./...`**, **`staticcheck ./...`**, `go test -race`, `errcheck`; security: **`gosec ./...`** |
| Unit testing | `go test ./... -v -cover -coverprofile=coverage.out`; `go tool cover -func=coverage.out`; `go-junit-report` se JUnit |
| Dependency scanning | **`govulncheck ./...`** (official, reachability-aware), `nancy`, Trivy |
| DAST | Binary background mein, ZAP baseline |

**⭐ Go Scripted — Bugs analysis (tumhara ticket, Employee API):**
```groovy
node('linux') {
    String failedStage = ''
    try {
        stage('Checkout') { failedStage = 'Checkout'; checkout scm }
        stage('Build')    { failedStage = 'Build';    sh 'go mod download && go build ./...' }
        stage('Bugs Analysis') {
            failedStage = 'Bugs Analysis'
            sh '''
                go vet ./...
                staticcheck ./...
                go test -race -count=1 ./...
                gosec -fmt=json -out=gosec.json ./... || true
            '''
            archiveArtifacts artifacts: 'gosec.json', allowEmptyArchive: true
        }
    } catch (e) {
        currentBuild.result = 'FAILURE'
        notifyPipeline(status: 'FAILURE', failedStage: failedStage, reason: e.getMessage())   // shared library
        throw e
    } finally {
        cleanWs()
    }
}
```
> **Tools agent par kaise aate hain:** `go install honnef.co/go/tools/cmd/staticcheck@latest` / `github.com/securego/gosec/v2/cmd/gosec@latest`, ya pinned binary download (licence scan wala pattern), `$(go env GOPATH)/bin` PATH mein.

| Go tool | Kya pakadta hai |
|---|---|
| `go vet` | Suspicious constructs (printf format mismatch, unreachable code, copylocks) |
| `staticcheck` | Deeper bugs, deprecated API, simplifications |
| `go test -race` | **Data races** (concurrent code) |
| `errcheck` | Ignored errors |
| `gosec` | Security issues (hardcoded creds, weak crypto, SQL string concat) |
| `govulncheck` | Dependencies/stdlib ki **known vulnerabilities jo code actually call karta hai** |

**Q&A**

🟢 **Q18. Go ke liye CI stages batao.** `go mod download` → build → `gofmt/vet/golangci-lint` → `go test -race -cover` → `govulncheck` → (Sonar) → artifact binary.

🟡 **Q19. `go vet` aur `staticcheck` aur `golangci-lint` mein farak?** `go vet` built-in basic; `staticcheck` deeper third-party; `golangci-lint` multiple linters (staticcheck, errcheck, etc.) ko ek saath chalata hai.

🟡 **Q20. `-race` kyun?** Concurrent (goroutines) code mein data races detect karta hai; CI mein recommended (thoda slow).

🔴 **Q21. `govulncheck` vs Trivy/Dependency scan?** `govulncheck` call graph se batata hai ki vulnerable function **actually reachable** hai ya nahi (kam noise). Trivy go.mod ke saare known CVEs deta hai.

🧨 **Q22. Go binary CI mein kaise cross-compile (Graviton ke liye)?** `GOOS=linux GOARCH=arm64 go build -o bin/employee-api-arm64 ./...`.

🛠️ **Q23. `go: command not found` pipeline mein.** Agent par Go nahi/PATH mein nahi; `tools` (Go plugin) ya `export PATH=$PATH:/usr/local/go/bin`.

## 8.5 Language-wise tool matrix (ek jagah)

| Stage | Java | React | Python | Go |
|---|---|---|---|---|
| Compile/Build | `mvn compile` | `npm ci && npm run build` | `compileall`, venv install | `go build ./...` |
| Static analysis | Sonar, Checkstyle, PMD | ESLint, Sonar | flake8, pylint, mypy, Sonar | golangci-lint, gofmt, Sonar |
| Bugs analysis | SpotBugs (+FindSecBugs) | ESLint rules, Sonar | Bandit, pylint errors | `go vet`, staticcheck, `-race`, gosec |
| Unit tests | JUnit + JaCoCo | Jest `--coverage` | pytest + pytest-cov | `go test -cover` |
| Dependency scan | OWASP DC / Trivy | `npm audit` / Trivy | pip-audit / Trivy | govulncheck / Trivy |
| DAST | ZAP | ZAP | ZAP | ZAP |
| Package | `mvn package` (jar) | `build/` static | wheel/venv/source | static binary |
| Cache | `~/.m2` | `~/.npm` | `~/.cache/pip` | `$GOMODCACHE` |

---

# 9. SonarQube: Authentication, Authorization, Quality Gates, Extensions, Ansible

> Sprint-0 §17 mein SonarQube basics hain (static analysis, Quality Gate/Profile, architecture). Yahan Sprint-3 ke angles.

## 9.1 Authentication (SonarQube)

| Method | Detail |
|---|---|
| **Local users** | SonarQube ka apna DB; default `admin/admin` (**pehle login par badlo**) |
| **LDAP / AD** | `sonar.security.realm=LDAP` + `ldap.url`, `ldap.bindDn`... (`sonar.properties`) |
| **SAML / OIDC / GitHub / GitLab OAuth** | SSO (Developer edition+ mein kai providers; GitHub/GitLab/SAML Community Build mein bhi limited) *(edition ke hisaab se verify)* |
| **Tokens** | CI/scanner ke liye **user token**, **project analysis token**, **global analysis token** (`sonar.token`); password nahi |

**Steps (demo):** admin password change → `sonar.forceAuthentication=true` (anonymous browse band) → users/groups banao → token generate (My Account → Security) → Jenkins Credentials (Secret text) mein → `withSonarQubeEnv`.

## 9.2 Authorization (Dev: Execute, QA: Execute, DevOps: All)

**Groups:** `sonar-administrators` (default), `sonar-users`, custom: `dev`, `qa`, `devops`.

| Level | Permissions |
|---|---|
| **Global** | Administer System, Administer Quality Gates, Administer Quality Profiles, Execute Analysis, Create Projects |
| **Project** | Browse, See Source Code, Administer Issues, Administer Security Hotspots, **Execute Analysis**, Administer |

| Role | Mapping |
|---|---|
| **Dev (Execute)** | Browse + See Source Code + **Execute Analysis** |
| **QA (Execute)** | Browse + See Source Code + **Execute Analysis** (+ Administer Issues, optional) |
| **DevOps (All)** | Administer System/Quality Gates/Profiles + project Administer |

**Permission Templates:** naye projects par default permissions automatically (e.g. `dev`, `qa` ko Browse+Execute Analysis). **Admin → Security → Permission Templates**.

## 9.3 Quality Gates

**Quality Gate** = pass/fail conditions, mostly **new code** par (Clean as You Code).

| Metric (typical "Sonar way") | Condition |
|---|---|
| Coverage on new code | ≥ 80% |
| Duplicated lines on new code | ≤ 3% |
| New issues | No new bugs/vulnerabilities (reliability/security rating A) |
| Security Hotspots reviewed | 100% |
| Maintainability rating (new) | A |

**Custom gate:** Quality Gates → Create → Add Condition (metric, operator, value) → **Set as Default** / project par assign.
```bash
# API se (Ansible/automation)
curl -u $TOKEN: -X POST "$SONAR/api/qualitygates/create" -d name=CI-Gate
curl -u $TOKEN: -X POST "$SONAR/api/qualitygates/create_condition" -d gateName=CI-Gate -d metric=new_coverage -d op=LT -d error=80
curl -u $TOKEN: -X POST "$SONAR/api/qualitygates/select" -d gateName=CI-Gate -d projectKey=salary-api
```
**Jenkins:** `waitForQualityGate abortPipeline: true` + SonarQube **webhook** → `https://jenkins/sonarqube-webhook/`.

## 9.4 Extensions (plugins)

SonarQube Marketplace se (Administration → Marketplace) ya `$SONARQUBE_HOME/extensions/plugins/*.jar` mein manually (restart). Examples: language analyzers (Java, Python, JS/TS, Go, C#...), community plugins (Checkstyle/PMD/SpotBugs import, dependency-check import, authentication/SSO, branch plugins *(unofficial; edition limits)*). **Explore karna hai (backlog):** kaunse plugin official, kaunse community, compatibility version, security risk (third-party jar).

## 9.5 Ansible se SonarQube config

**Role tasks (concept):**
```text
1. System: sysctl vm.max_map_count=262144, fs.file-max=65536; ulimit nofile 131072, nproc 8192 (limits.d)
2. Java 17, PostgreSQL (DB + user), (Nginx reverse proxy optional)
3. sonarqube user + unzip distribution → /opt/sonarqube
4. sonar.properties template: sonar.jdbc.url/username/password (Vault), sonar.web.port, sonar.search.javaOpts
5. systemd unit (Type=forking / simple, LimitNOFILE), enable --now
6. wait_for port 9000 + /api/system/status == UP
7. Post-config via REST API (ansible.builtin.uri + token): change admin password, create groups, permission templates, quality gate, set default
```
```yaml
- name: Kernel param for Elasticsearch
  ansible.posix.sysctl: { name: vm.max_map_count, value: "262144", state: present, sysctl_set: true }

- name: Wait for SonarQube UP
  ansible.builtin.uri:
    url: "http://localhost:9000/api/system/status"
    return_content: true
  register: sq
  until: "'\"status\":\"UP\"' in sq.content"
  retries: 30
  delay: 10

- name: Create dev group
  ansible.builtin.uri:
    url: "http://localhost:9000/api/user_groups/create"
    method: POST
    user: "{{ sonar_admin_token }}"
    password: ""
    force_basic_auth: true
    body_format: form-urlencoded
    body: { name: dev }
    status_code: [200, 400]          # 400 = already exists (idempotent)
```
**Playbook/Role separation:** (Sarthak/Shivam ke tickets) role = reusable package; playbook = hosts + role call + vars.

**Q&A**

🟢 **Q24. Quality Gate kya hai?** Pass/fail rules (coverage, new bugs, duplication...). Fail hone par pipeline rukti hai.

🟡 **Q25. Quality Gate aur Quality Profile mein farak?** Profile = kaun se **rules** (language-wise). Gate = metrics ke **thresholds** (pass/fail).

🟡 **Q26. "New code" par gate kyun, poore code par kyun nahi?** Clean as You Code: purana debt block na kare, naya code clean rahe.

🟡 **Q27. SonarQube authentication/authorization kaise setup ki?** Local/LDAP/SSO; token CI ke liye; groups (dev/qa/devops) + global/project permissions + permission template; `forceAuthentication`.

🔴 **Q28. `waitForQualityGate` kaise kaam karta hai?** Scanner analysis report bhejta hai; SonarQube process karke gate result **webhook** se Jenkins ko POST karta hai; Jenkins step us result par wait karta hai. Webhook na ho toh timeout.

🔴 **Q29. Sonar server start nahi ho raha (Elasticsearch error).** `vm.max_map_count` kam, file descriptors/ulimit, Java version, memory; logs `/opt/sonarqube/logs/es.log`, `web.log`.

🧨 **Q30. Token kyun, password kyun nahi?** Revocable, scoped, rotate aasaan; password leak hone par account compromise.

🧨 **Q31. Extensions explore karne mein kya dhyan rakhoge?** Official vs community, SonarQube version compatibility, maintenance activity, security (third-party jar), license/edition limitations.

🧨 **Q32. SonarQube config ko Ansible se idempotent kaise rakha?** Package/service modules, `template`, API calls mein "already exists" status (400) accept ya pehle GET se check, handlers se restart.

---
# 10. Application CI Pipelines (OTMS: Attendance, Employee, Salary, Notification, Frontend)

> Backlog: **"Set CI pipeline for X API using shared library"**. OTMS ke 5 apps ka architecture/ports Sprint-01 README §3 mein hai.

## 10.1 Kaunsa app kis language ka, CI mein kya hoga

| App | Language | Build | Tests | Analysis | Artifact |
|---|---|---|---|---|---|
| **Employee API** ⭐ | Go (Gin) | `go build` | `go test -race -cover` | golangci-lint, `go vet`, Sonar, gosec | Static binary (`employee-api`) |
| **Salary API** | Java (Spring Boot) | `mvn package` | JUnit + JaCoCo | Sonar, SpotBugs, OWASP DC | `salary-*.jar` |
| **Attendance API** | Python (Flask) | venv/Poetry install | pytest + coverage | flake8/pylint, Bandit, Sonar | Source + lockfile / wheel |
| **Notification Worker** | Python | pip + venv | pytest | same as Python | Source |
| **Frontend** | React (Node 16.15.1) | `npm ci && npm run build` | Jest | ESLint, Sonar, `npm audit` | `build/` static |

## 10.2 Design: "patla Jenkinsfile, mota library"

```text
App repo (Employee-api)                        Shared_Library repo
 └── Jenkinsfile (5-10 lines)    ─ @Library ─>  vars/goCI.groovy
                                                  ├─ commitSignoff()
                                                  ├─ credScan()
                                                  ├─ build / vet / lint / test
                                                  ├─ sonarScan() + qualityGate()
                                                  ├─ dependencyScan() / licenceScan()
                                                  ├─ packageArtifact()
                                                  └─ notifyPipeline()  (post)
```
```groovy
// Employee-api/Jenkinsfile
@Library('Shared_Library@v1.0.0') _
goCI(
    appName:      'employee-api',
    sonarProject: 'employee-api',
    slackChannel: '#ci-employee',
    emailTo:      'team@example.com',
    minCoverage:  70
)
```
```groovy
// vars/goCI.groovy (skeleton)
def call(Map cfg) {
    node('linux') {
        String failedStage = ''
        try {
            stage('Checkout')       { failedStage = 'Checkout';       checkout scm }
            stage('Commit Sign-off'){ failedStage = 'Commit Sign-off'; commitSignoff() }
            stage('Credential Scan'){ failedStage = 'Credential Scan'; credScan() }
            stage('Build')          { failedStage = 'Build';          sh 'go mod download && go build ./...' }
            stage('Static Analysis'){ failedStage = 'Static Analysis'; sh 'gofmt -l . | (! grep .) && go vet ./... && golangci-lint run' }
            stage('Unit Tests')     { failedStage = 'Unit Tests';     sh "go test ./... -race -coverprofile=coverage.out && go tool cover -func=coverage.out" }
            stage('SonarQube')      { failedStage = 'SonarQube';      sonarScan(cfg.sonarProject); qualityGate() }
            stage('Dependency+Licence') {
                failedStage = 'Dependency+Licence'
                parallel(
                    'govulncheck': { sh 'govulncheck ./...' },
                    'licence':     { licenceScan(severity: 'HIGH,CRITICAL') }
                )
            }
            stage('Package')        { failedStage = 'Package'; sh "go build -o bin/${cfg.appName} ." ; archiveArtifacts "bin/${cfg.appName}" }
        } catch (e) {
            currentBuild.result = 'FAILURE'
            notifyPipeline(status: 'FAILURE', failedStage: failedStage, reason: e.getMessage(), channel: cfg.slackChannel, to: cfg.emailTo)
            throw e
        } finally {
            if (currentBuild.currentResult == 'SUCCESS') { notifyPipeline(status: 'SUCCESS', channel: cfg.slackChannel, to: cfg.emailTo) }
            cleanWs()
        }
    }
}
```

## 10.3 Triggers aur Branching

| Event | Jenkins action |
|---|---|
| **Pull Request** | Fast checks: sign-off, secrets, build, tests, Sonar (PR analysis), scans. **AMI/deploy nahi** |
| **Merge to `main`** | Full CI + artifact + AMI bake (§6.4) |
| **Tag `vX.Y.Z`** | Release build |

- **GitHub Webhook** → Jenkins (`/github-webhook/`) + **Multibranch Pipeline**; credential: GitHub PAT (Jenkins Credentials).
- Branch naming/ticket traceability: `SCRUM-<id>-<name>` (Sprint-0 §19).

## 10.4 Q&A

🟡 **Q1. Employee CI pipeline ke stages batao aur kyun is order mein.** Checkout → sign-off → secrets (sasta, fast) → build → lint/vet → tests+coverage → Sonar + gate → dependency+licence (parallel) → package → notify. Fail-fast.

🔴 **Q2. 5 apps ke liye alag pipeline likhi ya ek?** Har app ka patla Jenkinsfile + language-wise library function (`goCI`, `javaCI`, `pythonCI`, `reactCI`); common stages (`credScan`, `licenceScan`, `notifyPipeline`) shared. Naya app = 5 lines.

🔴 **Q3. Library update se app pipelines break na hon, kaise?** Version tag pin (`@v1.0.0`), semver, test pipeline, backward-compatible `Map` params.

🟡 **Q4. PR aur main par alag behaviour kaise?** `when { changeRequest() }` / `branch 'main'` ya library mein `env.CHANGE_ID`/`env.BRANCH_NAME` check; AMI/deploy sirf main.

🧨 **Q5. Monorepo ho toh?** Path-based trigger (`when { changeset 'employee/**' }`), per-folder pipeline.

🧨 **Q6. Jenkinsfile mein secrets kaise?** `withCredentials`/`credentials()`; Sonar token, Slack webhook, SMTP, GitHub PAT sab Credentials mein.

🛠️ **Q7. Webhook se build trigger nahi ho raha.** GitHub → Recent Deliveries (status code), Jenkins URL reachable (SG/ALB), plugin (GitHub), crumb/CSRF (`/github-webhook/` ka trailing slash), Multibranch scan.

---

# 11. AWS IAM (Identity and Access Management)

> Backlog: custom policies, **pre-existing policies**, users aur groups (dev, management, prod), roles. **"Explore the various methods of user & group creation"**, **"supporting script/code submit karna"**.

## 11.1 IAM concepts

| Term | Matlab |
|---|---|
| **User** | Ek insaan/app ki long-term identity (console password / access keys) |
| **Group** | Users ka collection, policies group par attach |
| **Role** | **Temporary credentials** wali identity (AssumeRole); users, EC2, Lambda, cross-account assume karte hain |
| **Policy** | JSON permissions document |
| **Principal** | Request karne wala (user/role/service) |

> 🔑 **Best practice:** Humans = groups ke through permissions; **applications/EC2 = roles** (access keys instance par nahi); root account use nahi, MFA ON; **least privilege**.

## 11.2 Policy structure

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOnlyEC2AndStartStopTagged",
      "Effect": "Allow",
      "Action": ["ec2:Describe*"],
      "Resource": "*"
    },
    {
      "Sid": "StartStopDevInstances",
      "Effect": "Allow",
      "Action": ["ec2:StartInstances", "ec2:StopInstances"],
      "Resource": "arn:aws:ec2:ap-south-1:*:instance/*",
      "Condition": { "StringEquals": { "aws:ResourceTag/Environment": "dev" } }
    }
  ]
}
```
| Element | Matlab |
|---|---|
| `Effect` | `Allow` / `Deny` |
| `Action` | API calls (`s3:GetObject`) |
| `Resource` | ARN jis par lagu |
| `Condition` | Tag/IP/MFA/time jaisi conditions |
| `Principal` | Resource-based/trust policy mein kaun |

**Policy evaluation logic (⭐):**
```text
1. By default sab DENY (implicit deny)
2. Explicit ALLOW → allowed
3. Explicit DENY → hamesha jeet-ta hai (allow ko override)
```

### Policy types

| Type | Detail |
|---|---|
| **AWS managed** | AWS ne bani (`AmazonEC2FullAccess`, `AmazonVPCFullAccess`, `ReadOnlyAccess`) |
| **Customer managed** | Tumhari reusable policies (**custom policy as per limited access**) |
| **Inline** | Ek hi user/role ke saath embedded (reuse nahi) |
| **Resource-based** | Resource par (S3 bucket policy, trust policy) |
| Others | Permission boundary, SCP (Organizations), session policy |

## 11.2b Custom policy vs Pre-existing policies (backlog ke do tickets)

| | Pre-existing (AWS managed) | Custom (customer managed) |
|---|---|---|
| Kab | Quick, standard access (EC2 full, VPC) | **Limited/least-privilege** access |
| Pro | Maintained by AWS, fast | Exact permissions, tag/resource conditions |
| Con | Aksar zyada broad | Khud maintain karna |
| Example | `AmazonEC2FullAccess`, `AmazonVPCFullAccess` | Sirf dev tagged instances start/stop |

## 11.3 Users, Groups (dev, management, prod) aur Roles

```text
Groups:  dev (EC2/VPC limited, no IAM)   management (billing/read-only)   prod (restricted, MFA required)
Users :  alice → dev     bob → management     carol → prod
Roles :  EC2-AppRole (S3 read, SSM)   Jenkins-AMI-Role (Packer perms)   CrossAccountAdmin (assume via STS)
```

**Role = Trust policy + Permissions policy**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
```
EC2 par role **Instance Profile** ke through attach hota hai.

## 11.4 "Various methods of user & group creation" (backlog ka point)

| Method | Example |
|---|---|
| **AWS Console** | IAM → Users → Create user → group select |
| **AWS CLI** | `aws iam create-user`, `create-group`, `add-user-to-group`, `attach-group-policy` |
| **Terraform** | `aws_iam_user`, `aws_iam_group`, `aws_iam_group_membership`, `aws_iam_group_policy_attachment` |
| **CloudFormation** | `AWS::IAM::User/Group` |
| **SDK (boto3)** | Script se bulk creation |
| **IAM Identity Center (SSO)** | Workforce users central directory se (recommended multi-account) |
| **Ansible** | `amazon.aws.iam_user`/`iam_group` collections |

**CLI script (supporting automation):**
```bash
#!/usr/bin/env bash
set -euo pipefail
for g in dev management prod; do
  aws iam create-group --group-name "$g" || true
done

# Pre-existing policies attach
aws iam attach-group-policy --group-name dev --policy-arn arn:aws:iam::aws:policy/AmazonEC2ReadOnlyAccess
aws iam attach-group-policy --group-name management --policy-arn arn:aws:iam::aws:policy/job-function/Billing

# Custom policy
aws iam create-policy --policy-name DevStartStop --policy-document file://dev-startstop.json
aws iam attach-group-policy --group-name dev --policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/DevStartStop

# Users + membership
aws iam create-user --user-name alice
aws iam add-user-to-group --user-name alice --group-name dev
aws iam create-login-profile --user-name alice --password '<TempPwd>' --password-reset-required

# Role for EC2
aws iam create-role --role-name EC2-AppRole --assume-role-policy-document file://trust-ec2.json
aws iam attach-role-policy --role-name EC2-AppRole --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name EC2-AppRole
aws iam add-role-to-instance-profile --instance-profile-name EC2-AppRole --role-name EC2-AppRole
```

## 11.5 Q&A

🟢 **Q1. IAM kya hai?** AWS ki access control service: kaun (identity) kis resource par kya (policy) kar sakta hai.

🟢 **Q2. User, Group, Role mein farak?** User = identity; Group = users ka set (policy attach karne ke liye); Role = temporary credentials wali identity jo koi bhi (user/service) assume kar sakta hai.

🟡 **Q3. Role kab use karte hain user ki jagah?** EC2/Lambda/Jenkins jaise services ke liye (access keys store nahi karni), cross-account access, temporary elevated access.

🟡 **Q4. Policy evaluation kaise hoti hai?** Default deny, explicit allow se allow, explicit deny sabse upar.

🟡 **Q5. AWS managed aur customer managed policy mein farak? Kab kaunsi?** Managed quick/broad; customer managed exact least-privilege.

🔴 **Q6. EC2 ko S3 access dena ho (keys ke bina)?** IAM Role (trust: ec2.amazonaws.com) + S3 policy → instance profile; SDK automatically IMDS se temporary creds leta hai.

🔴 **Q7. `iam:PassRole` kya hai?** Kisi service (EC2/Lambda) ko role attach karne ki permission; privilege escalation rokne ke liye restricted rakhte hain.

🔴 **Q8. Least privilege kaise implement karoge?** Chhoti custom policies, resource ARNs/tag conditions, permission boundaries, regular review (Access Analyzer/last-used), MFA.

🧨 **Q9. Access keys leak ho gaye toh?** Deactivate/delete turant, CloudTrail se activity dekho, rotate, role-based/Secrets Manager par shift.

🧨 **Q10. Prod group ke liye MFA kaise enforce?** Policy mein `Condition: { "Bool": {"aws:MultiFactorAuthPresent": "true"} }` (Deny without MFA).

🛠️ **Q11. "UnauthorizedOperation / AccessDenied" aa raha hai.** Policy missing, explicit deny (SCP/boundary), galat region/resource ARN, assumed role par permission nahi; CloudTrail event + `aws sts get-caller-identity`, IAM Policy Simulator.

---

# 12. AWS Network Skeleton (VPC, Subnets, IGW, NAT, Route Tables, NACL, SG, LB, SSH Key, Route 53)

> Backlog: "Setup as per dev infra diagram, show demo to reviewer by **actually destroying & creating it**; automation ho toh supporting script/code submit." ⭐ Tumhara ticket: **NACL rules**.

## 12.1 Dev infra ka reference design (OTMS ke liye)

```text
                              Internet
                                 │
                          ┌──────┴──────┐
                          │  Route 53   │  devsecurity.shop → ALB (Alias A)
                          └──────┬──────┘
                                 │
VPC 10.0.0.0/16 ─────────────────┼──────────────────────────────────────────
   AZ-a (ap-south-1a)            │               AZ-b (ap-south-1b)
 ┌──────────────────────────┐    │     ┌──────────────────────────┐
 │ Public 10.0.1.0/24       │    │     │ Public 10.0.2.0/24       │
 │  ALB node, NAT GW, Bastion    │     │  ALB node, NAT GW(opt)   │
 └───────────┬──────────────┘  IGW     └───────────┬──────────────┘
             │ (default route 0.0.0.0/0 → IGW for public RT)
 ┌───────────┴──────────────┐          ┌───────────┴──────────────┐
 │ Private-App 10.0.11.0/24 │          │ Private-App 10.0.12.0/24 │
 │  Frontend/Employee/Salary│          │  (ASG spreads instances) │
 │  Attendance/Notification │          │                          │
 └───────────┬──────────────┘          └───────────┬──────────────┘
             │ (default route → NAT GW)
 ┌───────────┴──────────────┐          ┌───────────┴──────────────┐
 │ Private-DB 10.0.21.0/24  │          │ Private-DB 10.0.22.0/24  │
 │  ScyllaDB / PostgreSQL / │          │  (replicas)              │
 │  Redis                   │          │                          │
 └──────────────────────────┘          └──────────────────────────┘
```

## 12.2 VPC aur Subnets

| Cheez | Detail |
|---|---|
| **VPC** | Apna virtual network. CIDR e.g. `10.0.0.0/16` (65,536 IPs). DNS hostnames/resolution enable |
| **Subnet** | VPC ka ek AZ mein chhota range. **Public** = route table mein IGW route; **Private** = IGW route nahi |
| AWS reserved IPs | Har subnet mein **5 IP reserved** (first 4 + last 1). `/24` = 256 − 5 = **251 usable** |
| CIDR planning | Overlap avoid (VPC peering/VPN), growth ke liye extra space |
| Multi-AZ | Kam se kam 2 AZ (HA, ALB ko 2+ AZ chahiye) |

**CIDR quick math:** `/16` = 65,536; `/20` = 4,096; `/24` = 256; `/28` = 16. Formula `2^(32−prefix)`.

## 12.3 IGW, NAT Gateway, Route Tables

| Component | Kaam |
|---|---|
| **Internet Gateway (IGW)** | VPC ko internet se jodta hai (2-way). Public subnet ka route `0.0.0.0/0 → igw-xxx` |
| **NAT Gateway** | **Private subnet ke instances ko outbound internet** (updates, package install), inbound internet se connection nahi. **Public subnet mein** hota hai + **Elastic IP** |
| **Route Table** | Subnet ka traffic kahan jayega. Hamesha `local` route (VPC CIDR). **Main** vs custom RT; subnet association |

| Subnet type | Route table |
|---|---|
| Public | `10.0.0.0/16 → local`, `0.0.0.0/0 → IGW` |
| Private-App | `10.0.0.0/16 → local`, `0.0.0.0/0 → NAT GW` |
| Private-DB | `10.0.0.0/16 → local` (internet bilkul nahi, ya NAT sirf updates ke liye) |

**NAT Gateway notes (⭐ interview):** managed, AZ-specific (HA ke liye har AZ mein ek), **cost = hourly + per GB data processing** (dev mein ek hi NAT rakh sakte ho, cost), NAT Instance purana/cheap alternative. **VPC Endpoints** (S3/DynamoDB Gateway endpoint free; Interface endpoints PrivateLink) se NAT traffic/cost kam.

**CLI script (VPC skeleton, supporting automation):**
```bash
#!/usr/bin/env bash
set -euo pipefail
REGION=ap-south-1
VPC=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16 --query Vpc.VpcId --output text)
aws ec2 modify-vpc-attribute --vpc-id $VPC --enable-dns-hostnames
aws ec2 create-tags --resources $VPC --tags Key=Name,Value=otms-dev-vpc

PUB_A=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.1.0/24  --availability-zone ${REGION}a --query Subnet.SubnetId --output text)
PUB_B=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.2.0/24  --availability-zone ${REGION}b --query Subnet.SubnetId --output text)
APP_A=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.11.0/24 --availability-zone ${REGION}a --query Subnet.SubnetId --output text)
APP_B=$(aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.12.0/24 --availability-zone ${REGION}b --query Subnet.SubnetId --output text)

IGW=$(aws ec2 create-internet-gateway --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id $IGW --vpc-id $VPC

PUB_RT=$(aws ec2 create-route-table --vpc-id $VPC --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $PUB_RT --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_A
aws ec2 associate-route-table --route-table-id $PUB_RT --subnet-id $PUB_B
aws ec2 modify-subnet-attribute --subnet-id $PUB_A --map-public-ip-on-launch

EIP=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
NAT=$(aws ec2 create-nat-gateway --subnet-id $PUB_A --allocation-id $EIP --query NatGateway.NatGatewayId --output text)
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT

APP_RT=$(aws ec2 create-route-table --vpc-id $VPC --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id $APP_RT --destination-cidr-block 0.0.0.0/0 --nat-gateway-id $NAT
aws ec2 associate-route-table --route-table-id $APP_RT --subnet-id $APP_A
aws ec2 associate-route-table --route-table-id $APP_RT --subnet-id $APP_B
echo "VPC=$VPC created"
```
> "Destroy & create demo": script ke saath ulta **teardown script** (NAT delete → EIP release → subnets/RT/IGW detach+delete → VPC delete) ya **Terraform `destroy`/`apply`** (§14). Order important: dependencies pehle hatao.

## 12.4 Security Group vs NACL (⭐ sabse popular sawal)

| | **Security Group (SG)** | **Network ACL (NACL)** |
|---|---|---|
| Level | **Instance/ENI** | **Subnet** |
| State | **Stateful** (return traffic auto allowed) | **Stateless** (inbound **aur** outbound dono rules) |
| Rules | Sirf **Allow** | **Allow + Deny** |
| Evaluation | Saare rules together | **Rule number ke order mein** (lowest first), pehla match jeetta hai |
| Default | Inbound deny, outbound allow all | **Default NACL: allow all**; **custom NACL: deny all** |
| Reference | Dusre SG ko source bana sakte ho | Sirf CIDR |
| Association | Ek instance par multiple SG | Ek subnet = ek NACL |

**Defence in depth:** NACL = subnet ki outer deewar (broad allow/deny, specific IP block), SG = fine-grained instance level.

## 12.5 ⭐ NACL rules (tumhara ticket)

> **Stateless** ka matlab: request allow kiya toh **response (return traffic)** ke liye alag rule chahiye. Clients **ephemeral ports** se connect karte hain, isliye outbound/inbound mein **1024–65535** allow karna padta hai.

**Public subnet NACL (ALB/NAT/Bastion):**

| Dir | Rule # | Type | Protocol | Port | Source/Dest | Action | Kyun |
|---|---|---|---|---|---|---|---|
| In | 100 | HTTP | TCP | 80 | 0.0.0.0/0 | ALLOW | Internet se HTTP |
| In | 110 | HTTPS | TCP | 443 | 0.0.0.0/0 | ALLOW | HTTPS |
| In | 120 | SSH | TCP | 22 | `<admin-IP>/32` | ALLOW | Bastion access |
| In | 130 | Custom TCP | TCP | 1024-65535 | 0.0.0.0/0 | ALLOW | Outbound ke **return traffic** (ephemeral) |
| In | `*` | All | All | All | 0.0.0.0/0 | DENY | Default deny |
| Out | 100 | HTTP/HTTPS | TCP | 80, 443 | 0.0.0.0/0 | ALLOW | Internet jana |
| Out | 110 | Custom TCP | TCP | 1024-65535 | 0.0.0.0/0 | ALLOW | Inbound requests ke **responses** |
| Out | 120 | App ports | TCP | 8080-8082, 80 | 10.0.11.0/24, 10.0.12.0/24 | ALLOW | ALB → private app |
| Out | `*` | All | All | All | 0.0.0.0/0 | DENY | |

**Private-App subnet NACL:**

| Dir | Rule # | Port | Source/Dest | Action | Kyun |
|---|---|---|---|---|---|
| In | 100 | 80, 8080-8082, 5000 | 10.0.1.0/24, 10.0.2.0/24 (public/ALB) | ALLOW | ALB se app traffic |
| In | 110 | 22 | Bastion subnet / admin | ALLOW | SSH |
| In | 120 | 1024-65535 | 0.0.0.0/0 | ALLOW | NAT se aaye return traffic (updates) |
| Out | 100 | 443, 80 | 0.0.0.0/0 | ALLOW | NAT ke through updates/Package |
| Out | 110 | 5432, 9042, 6379 | 10.0.21.0/24, 10.0.22.0/24 | ALLOW | DB access |
| Out | 120 | 1024-65535 | 10.0.1.0/24, 10.0.2.0/24 | ALLOW | ALB ko response |

**Private-DB subnet NACL:** In: 5432/9042/6379 (+ 7000 node-to-node Scylla) sirf app subnets (10.0.11.0/24, 10.0.12.0/24) se + DB subnet ke andar; 22 bastion se; ephemeral return. Out: ephemeral to app subnets; 443 (updates, agar NAT).

> **Rule numbering tip:** 100, 110, 120 (gaps rakho taaki beech mein rule add ho sake).
> **Ephemeral range:** Linux clients 32768–60999, Windows 49152–65535, NAT GW/ELB 1024–65535, isliye **1024-65535** safe.

```bash
# NACL CLI
NACL=$(aws ec2 create-network-acl --vpc-id $VPC --query NetworkAcl.NetworkAclId --output text)
aws ec2 create-network-acl-entry --network-acl-id $NACL --ingress --rule-number 100 --protocol tcp --port-range From=80,To=80   --cidr-block 0.0.0.0/0 --rule-action allow
aws ec2 create-network-acl-entry --network-acl-id $NACL --ingress --rule-number 130 --protocol tcp --port-range From=1024,To=65535 --cidr-block 0.0.0.0/0 --rule-action allow
aws ec2 create-network-acl-entry --network-acl-id $NACL --egress  --rule-number 110 --protocol tcp --port-range From=1024,To=65535 --cidr-block 0.0.0.0/0 --rule-action allow
aws ec2 replace-network-acl-association --association-id <assoc-id> --network-acl-id $NACL
```

**NACL Q&A**

🟢 **Q1. NACL aur SG mein farak?** (upar table) Stateless subnet-level allow+deny vs stateful instance-level allow-only.

🟡 **Q2. NACL stateless hai toh kya karna padta hai?** Inbound aur outbound dono directions ke rules, aur **ephemeral ports (1024-65535)** return traffic ke liye.

🟡 **Q3. NACL rules ka evaluation order?** Rule number ascending; pehla match apply, baaki ignore; last `*` deny.

🔴 **Q4. Custom NACL banate hi sab traffic band kyun ho gaya?** Custom NACL ka default sab deny hota hai, rules add karne padte hain (default NACL sab allow).

🔴 **Q5. Ek specific malicious IP ko block kaise karoge?** NACL mein low rule number par **DENY** rule (SG mein deny nahi hota).

🧨 **Q6. NACL ke ek subnet par kitne?** Ek subnet = ek NACL (par ek NACL multiple subnets se associate ho sakti hai).

🛠️ **Q7. Instance se internet jaa nahi raha jabki SG sahi hai.** NACL outbound/ephemeral inbound rule, route table (NAT), NAT GW state, public IP/EIP; **Reachability Analyzer**, VPC Flow Logs.

🛠️ **Q8. SSH timeout.** SG port 22 + source IP, NACL 22 in + ephemeral out, route table, public IP/IGW, key permissions (`chmod 400`).

## 12.6 Security Groups: tier-wise design (OTMS)

| SG | Inbound | Outbound | Note |
|---|---|---|---|
| **alb-sg** | 80, 443 from `0.0.0.0/0` | App ports → app-sg | Public entry |
| **frontend-sg** | 80 from **alb-sg** | all | SSH from bastion-sg/admin |
| **employee-sg** | 8080 from alb-sg | 9042 → scylla-sg | |
| **attendance-sg** | 8081 from alb-sg | 5432 → postgres-sg | |
| **⭐ salary-sg** | **8082 from alb-sg**, 22 from bastion/admin `/32` | 9042 → scylla-sg, 6379 → redis-sg | Tumhara ticket |
| **notification-sg** | 5000 from internal (employee/ salary / scheduler) | SMTP, ES | |
| **scylla-sg** | 9042 from employee-sg + salary-sg, 7000 from scylla-sg (self), 22 admin | | |
| **postgres-sg** | 5432 from attendance-sg | | |
| **redis-sg** | 6379 from salary-sg | | |
| **bastion-sg** | 22 from admin `/32` | 22 → private SGs | Single entry for SSH |

> **SG referencing SG** (source = SG id) IPs change hone par bhi chalta hai (ASG ke dynamic instances ke liye ideal).

## 12.7 Load Balancers (ALB / NLB) aur Listener Rules

| | **ALB** (Application) | **NLB** (Network) | CLB |
|---|---|---|---|
| Layer | **L7** (HTTP/HTTPS) | **L4** (TCP/UDP/TLS) | Legacy |
| Routing | Host/path/header/query based | Port based | Basic |
| Use | Web apps, microservices | DBs, static IP, extreme performance | Avoid |
| Static IP | Nahi | **Haan** (EIP per AZ) | |

**ALB components:** Listener (port 80/443) → **Rules** (conditions + actions) → **Target Group** (instances/IPs) with **health check**.
```text
Listener :443 (ACM certificate)
  Rule 10: path /api/v1/employee/*    → TG employee   (8080, health /api/v1/employee/health)
  Rule 20: path /api/v1/attendance/*  → TG attendance (8081, health /api/v1/attendance/health)
  Rule 30: path /api/v1/salary/*      → TG salary     (8082, health /actuator/health)
  Default:                            → TG frontend   (80)
Listener :80 → redirect to HTTPS (301)
```
(Ye wahi routing hai jo Nginx Sprint-01 mein karta tha.)

**Health check parameters:** path, port, interval, healthy/unhealthy threshold, timeout, success codes. **Deregistration delay** (connection draining). **Sticky sessions** optional.

## 12.8 SSH Key aur Route 53

**SSH key pair:**
```bash
aws ec2 create-key-pair --key-name otms-dev --query KeyMaterial --output text > otms-dev.pem
chmod 400 otms-dev.pem
ssh -i otms-dev.pem ubuntu@<public-or-bastion-ip>
# Private instance: ProxyJump
ssh -J ubuntu@<bastion-ip> -i otms-dev.pem ubuntu@10.0.11.25
```
Public key AWS ke paas hota hai, private key tumhare paas (sirf ek baar download). Alternative: **SSM Session Manager** (keys/bastion/port 22 ki zaroorat nahi, IAM based).

**Route 53:**

| Cheez | Detail |
|---|---|
| **Hosted zone** | Domain ke DNS records (Public / Private) |
| **Records** | A, AAAA, CNAME, MX, TXT, **Alias** |
| **Alias vs CNAME** | Alias AWS resources (ALB, CloudFront) ko point karta hai, **root/apex domain par bhi chalta hai**, free queries; CNAME apex par nahi |
| **Routing policies** | Simple, Weighted, Latency, Failover, Geolocation |
| **Health checks** | Endpoint monitor, failover trigger |
| Domain delegation | External registrar (Hostinger) mein **NS records** Route 53 ke 4 nameservers par |

```text
devsecurity.shop  A (Alias) → ALB DNS name
www               CNAME/Alias → devsecurity.shop
```
(SSL/Certificate: Sprint-01 §13, ya ALB par **ACM**.)

## 12.9 Network Q&A

🟡 **Q9. Public aur private subnet mein farak?** Route table: public mein `0.0.0.0/0 → IGW`, private mein nahi (NAT ya koi nahi).

🟡 **Q10. Private instance ko internet kaise doge?** Public subnet mein **NAT Gateway** (+EIP), private route table mein `0.0.0.0/0 → NAT`.

🟡 **Q11. IGW aur NAT mein farak?** IGW two-way (public IP wale resources ke liye); NAT sirf outbound (private resources ke liye).

🔴 **Q12. NAT Gateway ka cost kaise kam karoge?** Dev mein ek NAT, **VPC endpoints** (S3), unnecessary outbound kam, NAT Instance (chhote dev), traffic ko cache/internal mirror.

🔴 **Q13. HA ke liye subnets/NAT kaise design?** 2+ AZ, har AZ mein subnets + NAT GW, ALB multi-AZ, ASG multi-AZ.

🔴 **Q14. ALB vs NLB kab?** HTTP routing = ALB; TCP/static IP/low latency (DB) = NLB.

🟡 **Q15. Listener rules kya hote hain?** Conditions (path/host/header) + action (forward/redirect/fixed-response); priority order.

🛠️ **Q16. ALB 502/503/504 deta hai.** 502 = backend galat response/connection reset; 503 = no healthy targets; 504 = backend timeout. Target health, SG (ALB→app), health check path/port, app logs, idle timeout.

🛠️ **Q17. Target group "unhealthy".** Health path/port/status code galat, SG block, app start nahi hua, grace period.

🧨 **Q18. SSH key kho gayi?** Private key recover nahi hoti; SSM Session Manager se access, ya nayi key ke saath AMI/volume swap, user-data se key inject.

🧨 **Q19. Alias vs CNAME?** Upar table.

---
# 13. Per-Service Infra (Instances, Auto Scaling, Security Group, Listener Rules) + Manual DB Setup

> Backlog: **Setup Infra for Employee / Salary / Attendance / Notification / Frontend**: Instances, Auto Scaling, Security Group, Listener Rules. ⭐ Tumhare: **Salary → Security Group**, **Frontend → Instances**. "All the components/sub-tasks should be mentioned explicitly" (demo mein har cheez naam se batao).

## 13.1 Per-service infra ka standard blueprint

```text
Route 53 → ALB (SG) → Listener rule → Target Group (health check)
                                           │
                               Auto Scaling Group (min/desired/max, multi-AZ private subnets)
                                           │
                               Launch Template (AMI, instance type, key, SG, IAM profile, user data)
                                           │
                               EC2 instances (app) ──→ DB tier (Scylla/Postgres/Redis) via SG
```

| Component | Setup (manual order) |
|---|---|
| 1. **AMI** | Base Ubuntu 24.04 ya CI-baked golden AMI (§6.4) |
| 2. **Security Group** | Tier SG (§12.6) |
| 3. **Instance (pehle ek manually)** | Launch, app install + verify (health endpoint) |
| 4. **Launch Template** | AMI + type + key + SG + IAM instance profile + user data |
| 5. **Target Group** | Protocol/port, **health check path** |
| 6. **ALB Listener rule** | Path → Target Group |
| 7. **Auto Scaling Group** | Launch template, subnets (2 AZ), TG attach, **health check type = ELB**, min/desired/max |
| 8. **Scaling policy** | Target tracking (CPU 50% / ALB request count per target) |
| 9. **Verify** | `curl https://devsecurity.shop/api/v1/employee/health`, instance terminate karke self-healing dekho |

## 13.2 Service-wise parameters

| Service | Port | Health check | Instance size (dev) | SG inbound | Listener rule |
|---|---|---|---|---|---|
| **Frontend ⭐ (Instances)** | 80 (Nginx) | `/` | t3.small/medium | 80 from alb-sg | Default rule → frontend TG |
| **Employee** (Go) | 8080 | `/api/v1/employee/health` | t3.small | 8080 from alb-sg | `/api/v1/employee/*` |
| **Attendance** (Flask) | 8081 | `/api/v1/attendance/health` | t3.small | 8081 from alb-sg | `/api/v1/attendance/*` |
| **Salary** (Spring Boot) | 8082 | `/actuator/health` | t3.medium (JVM heap) | **8082 from alb-sg** | `/api/v1/salary/*` |
| **Notification** | 5000 | (api mode endpoint) | t3.small | 5000 from internal SG | Internal/none (worker) |

> Docs mein ports alag-alag dikhte hain (Sprint-01 §3.5); **infra mein ek final mapping fix karo** aur SG, Target Group aur app config mein same rakho.

## 13.3 ⭐ Frontend: Instances (tumhara ticket)

**Kya karna hai:** React build ko Nginx se serve karne wale instance(s) banana.

```text
1. EC2 launch: Ubuntu 24.04, t3.small, private-app subnet, frontend-sg, key pair, IAM profile
2. User data / manual:  Node 16.15.1 (nvm), nginx install, git clone frontend, npm ci, npm run build
3. Nginx: root /var/www/frontend (build/), API calls → ALB path (same domain) ya proxy_pass
4. systemctl enable --now nginx ; curl localhost
5. Golden AMI bana (optional) → launch template → ASG
```
```nginx
server {
    listen 80;
    root /var/www/frontend;
    index index.html;
    location / { try_files $uri /index.html; }          # React SPA routing
    location /api/ { proxy_pass http://internal-alb-or-service; }   # agar Nginx proxy kare
}
```
**User data (concept):**
```bash
#!/bin/bash
apt-get update -y && apt-get install -y nginx git curl
# Node via nvm/NodeSource (16.15.1), repo clone, npm ci, npm run build → /var/www/frontend
systemctl enable --now nginx
```

## 13.4 ⭐ Salary: Security Group (tumhara ticket)

| Direction | Port | Source / Dest | Kyun |
|---|---|---|---|
| In | **8082/TCP** | **alb-sg** | Sirf ALB se app traffic (internet se seedha nahi) |
| In | 22/TCP | bastion-sg ya admin `/32` | SSH controlled |
| Out | 9042 | scylla-sg | Salary data |
| Out | 6379 | redis-sg | Cache |
| Out | 443 | 0.0.0.0/0 | Package/updates (NAT ke through) |

```bash
SG=$(aws ec2 create-security-group --group-name salary-sg --description "Salary API" --vpc-id $VPC --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 8082 --source-group $ALB_SG
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 22   --cidr <ADMIN_IP>/32
```
**Q:** *Salary SG mein port 8082 `0.0.0.0/0` kyun nahi?* Backend ko sirf ALB se reachable hona chahiye; seedha internet exposure attack surface badhata hai; SG-to-SG reference se ASG ke dynamic IPs bhi cover.

## 13.5 Auto Scaling aur Launch Template (concepts)

| Term | Detail |
|---|---|
| **Launch Template** | Instances ka blueprint (AMI, type, key, SG, user data, IAM profile, tags); versioned (Launch Configuration purana) |
| **ASG** | min / desired / max, multi-AZ subnets, health check |
| **Health check type** | **EC2** (instance status) vs **ELB** (app level, recommended jab ALB ho) |
| **Scaling** | **Target tracking** (CPU 50%, `ALBRequestCountPerTarget`), Step, Scheduled, Predictive |
| **Cooldown / warm-up** | Scale events ke beech wait / naye instance ko metrics mein count karne ka delay |
| **Instance Refresh** | Naya AMI/launch template version ka rolling replacement |
| **Lifecycle hooks** | Launch/terminate par custom action |
| Termination policy | Default: AZ balance, phir oldest launch template |

```text
Min 1 / Desired 2 / Max 4  → 2 AZ mein 1-1 instance
Instance crash → ASG naya launch → ALB health pass → traffic
```
**Q&A**

🟡 **Q1. ASG kya karta hai?** Instances ka count demand ke hisaab se scale aur unhealthy ko replace karta hai.

🟡 **Q2. Launch Template vs Launch Configuration?** Template versioned, naye features (mixed instances, T-series unlimited); Configuration legacy.

🔴 **Q3. ASG health check type ELB kyun?** EC2 check sirf VM zinda dekhta hai; ELB check app respond kar raha hai ya nahi, isliye hung app bhi replace.

🔴 **Q4. Stateless/stateful: kisko ASG mein?** App tier (stateless) ASG; DB (stateful, data volume/cluster membership) fixed instances/managed service.

🧨 **Q5. Naya version deploy kaise karoge ASG mein?** Naya AMI → launch template new version → **Instance Refresh** (min healthy %) ya blue/green ASG.

🛠️ **Q6. ASG instance baar-baar terminate ho rahi hai.** Health check fail (app start slow → grace period), user data fail, SG/ALB health path, AMI issue; ASG activity history.

## 13.6 Manual DB setup: ScyllaDB, PostgreSQL, Redis (+ "Explore LB options")

| DB | Instances | SG inbound | Notes |
|---|---|---|---|
| **ScyllaDB** | Storage-optimized/NVMe ideal (i-series); min 4 GB RAM POC | **9042** from employee-sg + salary-sg; **7000** from scylla-sg (self); 22 admin | Multi-node cluster, seeds, XFS (Sprint-01 §11) |
| **PostgreSQL** | m/r series, gp3 volume | **5432** from attendance-sg | Primary + optional replica (Sprint-01 §10) |
| **Redis** | r series (memory) | **6379** from salary-sg (+ employee/attendance optional) | Master-replica + Sentinel (Sprint-01 §12) |

### LB options (backlog: "Explore the potential LB options")

| DB | LB/HA approach | Reason |
|---|---|---|
| **ScyllaDB** | **Koi LB nahi**: driver **token-aware, client-side load balancing**, multiple contact points | Scylla/Cassandra drivers khud nodes ko discover karke balance karte hain. LB topology chhupa deta hai, token-awareness kam karta hai. NLB sirf single-endpoint convenience ke liye (nahi recommended) |
| **PostgreSQL** | **Internal NLB (TCP 5432)** → primary; ya **HAProxy**/**PgBouncer** (connection pooling) + **Patroni** failover; read replicas ke liye read endpoint | L4 enough; write ek hi primary par jaana chahiye (ALB L7 kaam nahi) |
| **Redis** | **Sentinel** (client Sentinel se master pata kare), ya **HAProxy** health-check-based, ya **NLB**; Cluster mode mein client-side slots | Failover ke baad naya master discover hona chahiye |
| General | **NLB (internal)** private subnet mein, TCP health checks; **static IP/EIP**, preserve client IP | |
| Managed alternatives | RDS (Multi-AZ endpoint), ElastiCache, Amazon Keyspaces | Operations kam |

**Q&A**

🔴 **Q7. DB ke liye ALB kyun nahi, NLB kyun?** ALB HTTP (L7) ke liye; DB protocols TCP (L4) hain, isliye NLB/HAProxy.

🔴 **Q8. ScyllaDB ko LB ke peeche rakhna chahiye?** Aam taur par nahi; client drivers token-aware routing se direct best replica se baat karte hain, LB extra hop aur awareness kam karta hai.

🧨 **Q9. PostgreSQL mein read/write split kaise?** Primary (write) + replica (read) alag endpoints; app/ORM read-write routing, ya pgpool/HAProxy.

🧨 **Q10. DB instances private subnet mein kyun, public mein kyun nahi?** Direct internet exposure nahi; sirf app SG se access; admin access bastion/SSM se.

---

# 14. Terraform: Static vs Module (Documentation + ⭐ Comparison)

## 14.1 Terraform basics (jo interview mein pehle poochha jaata hai)

**Terraform** = **Infrastructure as Code (IaC)** tool (HashiCorp), declarative HCL. Cloud resources (AWS VPC, EC2...) code se create/update/destroy.

```text
Write (.tf) → terraform init → terraform plan → terraform apply → state file update
```

| Concept | Matlab |
|---|---|
| **Provider** | Plugin jo cloud API se baat kare (`aws`) |
| **Resource** | Banane wali cheez (`aws_vpc`) |
| **Data source** | Existing cheez padhna (`data "aws_ami"`) |
| **Variable / Output / Locals** | Input / jo bahar chahiye / internal values |
| **State** (`terraform.tfstate`) | Real infra aur code ka mapping |
| **Backend** | State kahan (local, **S3 + locking**) |
| **Module** | Reusable resources ka package |
| **Workspace** | Same code, alag state (dev/stage) |
| `count` / `for_each` | Multiple resources |
| `depends_on` | Explicit dependency |
| `lifecycle` | `create_before_destroy`, `prevent_destroy`, `ignore_changes` |

**Commands:** `terraform fmt`, `validate`, `init`, `plan -out=tfplan`, `apply tfplan`, `destroy`, `output`, `state list`, `import`, `taint`/`-replace`.
**Remote state:** S3 bucket (versioned, encrypted) + locking (DynamoDB lock table, ya newer S3 native lockfile); state mein secrets ho sakte hain, isliye access restricted.

## 14.2 Static (flat) Terraform kya hai

Ek hi root config jisme resources **seedhe, environment-specific values ke saath** likhe hain (kam abstraction).

```text
terraform-static/
├── main.tf          # VPC, subnets, SG, EC2 sab direct resources
├── variables.tf
├── terraform.tfvars # dev-specific values
├── outputs.tf
├── providers.tf / versions.tf / backend.tf
└── README.md
```
```hcl
resource "aws_vpc" "main" { cidr_block = "10.0.0.0/16" }
resource "aws_subnet" "public_a" {
  vpc_id = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
  availability_zone = "ap-south-1a"
}
# ... har resource explicitly
```
**Documentation mein kya likhna hai (acceptance criteria):** purpose, structure, **environment-specific values**, dependencies (provider/versions/backend/IAM), kaise run karna hai, kaise safely modify karna hai (state, plan review), outputs.

## 14.3 Module kya hai

Reusable, parameterized package: **inputs (variables) → resources → outputs**.

```text
modules/vpc/
├── main.tf  variables.tf  outputs.tf  versions.tf  README.md
envs/dev/main.tf  (module "vpc" { source = "../../modules/vpc" ... })
```
```hcl
# modules/vpc/variables.tf
variable "vpc_cidr"       { type = string }
variable "public_subnets" { type = list(string) }
variable "azs"            { type = list(string) }

# modules/vpc/main.tf
resource "aws_vpc" "this" { cidr_block = var.vpc_cidr }
resource "aws_subnet" "public" {
  count             = length(var.public_subnets)
  vpc_id            = aws_vpc.this.id
  cidr_block        = var.public_subnets[count.index]
  availability_zone = var.azs[count.index]
}

# modules/vpc/outputs.tf
output "vpc_id"            { value = aws_vpc.this.id }
output "public_subnet_ids" { value = aws_subnet.public[*].id }

# envs/dev/main.tf
module "vpc" {
  source         = "../../modules/vpc"        # ya git::https://...//modules/vpc?ref=v1.2.0
  vpc_cidr       = "10.0.0.0/16"
  public_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  azs            = ["ap-south-1a", "ap-south-1b"]
}
```
**Module documentation mein kya:** purpose, **input variables** (name, type, default, description), **output values**, **usage examples**, reusable nature, version/compat. (Tool: `terraform-docs` auto-generate.)

## 14.4 ⭐ Comparison: Module vs Static (tumhara ticket)

| Parameter | **Static (flat)** | **Module** |
|---|---|---|
| **Reusability** | Low (copy-paste per env/project) | **High** (ek module, kai jagah) |
| **Maintainability** | Chhote setup mein simple; bada hone par duplication aur drift | Ek jagah fix, sab jagah lagu; zyada structured |
| **Consistency** | Alag copies mein farak aa sakta hai | Standard enforced |
| **Complexity / learning** | Kam, seedha | Zyada (inputs/outputs, versioning) |
| **Abstraction** | Nahi (resource directly dikhte hain) | Haan (details chhupti hain) |
| **Debugging** | Aasaan (flat) | Thoda mushkil (module boundary) |
| **Versioning** | Poora repo | Module ko **independently version** (`?ref=v1.2.0`) |
| **Testing** | Whole config | Module-level tests (terratest, `terraform test`) |
| **Blast radius** | Ek change poore config par | Module version bump se controlled rollout |
| **Environments** | `tfvars`/copy | Same module, alag inputs |
| **Use case** | Chhota/one-off infra, POC, learning, unique glue resources | **Repeated components** (VPC, EC2/ASG, SG, RDS), multi-env/team |
| **Risk** | Duplication | Over-abstraction, bahut chhote modules, breaking changes |

**Best practices:**
- **Static** ko tabhi jab one-off ho; repeat dikhte hi **module** nikaalo (rule of three).
- Modules **chhote aur single-purpose**, clear inputs/outputs, defaults sensible, **version pin**.
- Root config mein sirf module calls + environment values.
- Remote state + locking, `fmt/validate/plan` CI mein, policy checks (tflint, tfsec/checkov).
- Secrets state/tfvars mein plain nahi (Secrets Manager/SSM, `sensitive = true`).
- Module bahut generic mat banao (variable explosion).

**Recommendation line:** "Is project mein VPC, SG, EC2/ASG jaise repeated infra ke liye modules; environment-specific glue (dev root) static root config mein."

## 14.5 Terraform Q&A

🟢 **Q1. Terraform kya hai aur declarative ka matlab?** IaC tool; "kya chahiye" batate ho, Terraform "kaise" khud decide karta hai (desired state vs current state).

🟡 **Q2. `plan` aur `apply` mein farak?** `plan` preview (kya badlega), `apply` actual change. CI mein plan review ke baad apply.

🟡 **Q3. State file kya hai aur kyun important?** Code ↔ real resources mapping; isi se Terraform diff nikalta hai. Remote (S3 + lock), versioned, encrypted.

🔴 **Q4. State lock kyun?** Do log ek saath apply karen toh state corrupt na ho.

🔴 **Q5. Drift kya hai, kaise handle?** Manual console changes se real infra code se alag. `terraform plan` dikhata hai; ya toh code update ya apply se wapas.

🟡 **Q6. Module kya hai? Kab banate ho?** Reusable package; jab same pattern 2-3 jagah repeat ho.

🟡 **Q7. Module vs static ka comparison?** (upar table)

🔴 **Q8. `count` vs `for_each`?** `count` index-based (beech se element hatane par re-index → unwanted recreate); `for_each` key-based (stable, recommended).

🔴 **Q9. Existing manually-created infra ko Terraform mein kaise laoge?** `terraform import` (ya `import {}` block) + code likhna; plan clean hone tak adjust. **Is sprint ka manual infra Terraform mein convert** karne ka natural next step hai.

🧨 **Q10. Terraform vs Ansible?** Terraform provisioning (infra banana), Ansible configuration (andar kya install/config). Saath use hote hain.

🧨 **Q11. `terraform destroy` se pehle kya dhyan?** Plan dekho (`destroy -plan`), `prevent_destroy` critical resources par, dependencies, data loss (DB), state backup.

🛠️ **Q12. `Error acquiring the state lock`.** Kisi aur ka apply chal raha ya crash ho gaya; verify, phir `terraform force-unlock <ID>` (soch ke).

---

# 15. Design Ansible Role: ScyllaDB, PostgreSQL, Redis (Design Doc)

> Backlog: *"Detailed documentation as per template which include **directory structure, flow diagram** etc. **Design document only**, implementation next sprint."* Ansible basics: **Sprint-0 §15**. Is section mein role **design** ke angle se sawal-jawab.

## 15.1 Role design doc ka template (har role ke liye)

```text
1. Introduction / Purpose           6. Handlers
2. Supported OS / Prerequisites     7. Templates / Files
3. Directory structure              8. Flow diagram
4. Variables (defaults / vars)      9. Example playbook + Inventory
5. Tasks (breakdown)               10. Validation / Testing (Molecule), Idempotency, Rollback
                                   11. Security (Vault), Troubleshooting, References
```

**Common skeleton:**
```text
roles/<name>/
├── defaults/main.yml      # user-overridable variables (low precedence)
├── vars/main.yml          # internal constants
├── tasks/{main,install,configure,service,verify}.yml
├── handlers/main.yml
├── templates/*.j2
├── files/
├── meta/main.yml          # dependencies, platforms
├── molecule/default/      # tests
└── README.md
```

## 15.2 ScyllaDB role

**Variables (defaults):**
```yaml
scylla_version: "2026.1"
scylla_cluster_name: "otms-dev"
scylla_seeds: ["10.0.21.10"]
scylla_listen_address: "{{ ansible_default_ipv4.address }}"
scylla_rpc_address: "{{ ansible_default_ipv4.address }}"
scylla_endpoint_snitch: "GossipingPropertyFileSnitch"
scylla_dc: "dc1"
scylla_rack: "rack1"
scylla_keyspaces: [{ name: employee_db, rf: 1 }]
```
**Tasks flow:**
```text
pre-checks (OS/RAM/CPU, XFS data disk) → add Scylla repo + key → install scylla
→ run scylla_setup (non-interactive options) / IO setup → template scylla.yaml + cassandra-rackdc.properties
→ sysctl/limits (aio-max-nr etc. via scylla_setup) → systemd enable --now scylla-server
→ wait_for port 9042 → verify `nodetool status` (UN) → create keyspaces (cqlsh) → handler: restart
```
**Templates:** `scylla.yaml.j2` (cluster_name, seeds, listen/rpc address, snitch), `cassandra-rackdc.properties.j2`.
**Notes:** multi-node mein seeds pehle node par pehle, phir baaki (serial: 1); NTP; ports 9042/7000/10000; `scylla_setup` non-interactive flags version ke hisaab se verify karo (`scylla_setup --help`).

## 15.3 PostgreSQL role

**Variables:**
```yaml
postgresql_version: 16
postgresql_listen_addresses: "127.0.0.1"          # private IP/'*' with pg_hba control
postgresql_port: 5432
postgresql_databases: [{ name: attendance_db }]
postgresql_users: [{ name: attendance, password: "{{ vault_attendance_db_password }}" }]
postgresql_hba_entries: [{ type: host, db: attendance_db, user: attendance, address: 10.0.11.0/24, method: scram-sha-256 }]
```
**Tasks flow:**
```text
apt install postgresql postgresql-contrib python3-psycopg2 (Ansible modules ke liye)
→ template postgresql.conf (listen_addresses, max_connections, shared_buffers) + pg_hba.conf
→ service enable --now → community.postgresql.postgresql_db / postgresql_user (become_user: postgres)
→ grants → verify (psql select 1) → handler: reload/restart
```
**Dhyan:** password plain nahi (Vault), `pg_hba.conf` change par **reload** (restart nahi), listen_addresses private, backup (pg_dump cron) separate task.

## 15.4 Redis role

**Variables:**
```yaml
redis_bind: "127.0.0.1 {{ ansible_default_ipv4.address }}"
redis_port: 6379
redis_requirepass: "{{ vault_redis_password }}"
redis_maxmemory: "1gb"
redis_maxmemory_policy: "allkeys-lru"
redis_appendonly: "yes"
redis_role: master          # master | replica
redis_replicaof: ""         # "10.0.21.30 6379" replica ke liye
```
**Tasks flow:**
```text
install redis (official repo) → sysctl vm.overcommit_memory=1 (+ THP disable) → template redis.conf
→ service enable --now → wait_for 6379 → verify redis-cli -a ping → (replica: replicaof) → handler: restart
```

## 15.5 Flow diagram (generic, har DB role)

```text
ansible-playbook db.yml -i inventory
        │
        v
  [pre_tasks: OS/disk/ports check]
        │
        v
  role: <db>
   ├─ install ──► repo/key + package
   ├─ configure ► template conf (Jinja2 + vars)   ──notify──► handler: restart/reload
   ├─ service ──► enable + start
   └─ verify ───► wait_for port + health command (nodetool / psql / redis-cli)
        │
        v
  [post_tasks: smoke test, summary]   → idempotent: dobara run = changed=0
```

## 15.6 Example playbook + inventory

```yaml
- name: Configure Scylla cluster
  hosts: scylla
  become: true
  serial: 1                    # rolling, ek node ek time
  roles: [scylla]
- name: Configure PostgreSQL
  hosts: postgres
  become: true
  roles: [postgresql]
- name: Configure Redis
  hosts: redis
  become: true
  roles: [redis]
```
```ini
[scylla]
scylla1 ansible_host=10.0.21.10
[postgres]
pg1 ansible_host=10.0.21.20
[redis]
redis1 ansible_host=10.0.21.30
[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/otms-dev.pem
```

## 15.7 Q&A (role design)

🟡 **Q1. Role ka directory structure explain karo.** tasks, handlers, defaults (low precedence), vars (high), templates (Jinja2), files, meta (deps), tests/molecule.

🟡 **Q2. Role design karte waqt kya sochte ho?** Single responsibility, variables se configurable (defaults), idempotent tasks, handlers, secrets Vault mein, OS-specific vars, docs + example, tests.

🔴 **Q3. `defaults` vs `vars` kab kaunsa?** User jo override kare → `defaults`; internal constants → `vars`.

🔴 **Q4. Scylla/Postgres/Redis role mein kya common, kya alag?** Common: install → configure (template) → service → verify. Alag: repo/packages, config files, health checks, DB-specific setup (keyspace/db-user/replica).

🔴 **Q5. Multi-node Scylla cluster role mein kaise handle?** `serial: 1` rolling, seeds variable, pehle seed node start, baaki join; `nodetool status` UN verify har node ke baad.

🧨 **Q6. Idempotency kaise test karoge?** Molecule mein converge dobara chalao; `changed=0` assert (idempotence step).

🧨 **Q7. Password rotation/secrets kaise?** Ansible Vault / SSM/Secrets Manager lookup; `no_log: true` sensitive tasks par.

🧨 **Q8. Role ko Jenkins CI mein kaise validate?** `yamllint` + `ansible-lint` + `--syntax-check` + Molecule (Docker/Vagrant driver; *agar Docker nahi toh Vagrant/EC2 driver*).

🛠️ **Q9. Handler chala hi nahi.** `notify` ka naam handler ke naam se exact match; task `changed` hona chahiye; handlers play ke end mein chalte hain (`meta: flush_handlers` se turant).

---

# 16. Beyond Expectation: Cost Optimization (Graviton / AMD / Intel + Pricing Calculator)

> Backlog: Graviton/ARM doc, AMD doc, Intel doc (AVX-512), **comparison**, **AWS Pricing Calculator** (step-by-step), aur **manual infra comparison** (direct servers vs ASG + instance type per component).
> ⚠️ **Prices/specs time ke saath badalte hain.** Yahan relative/conceptual comparison hai; exact numbers **AWS Pricing Calculator / EC2 pricing page** se verify karo.

## 16.1 Instance naming (pehle ye samjho)

```text
m7g.large
│ │ └─ size (nano, micro, small, medium, large, xlarge, 2xlarge...)
│ └─── generation (6, 7, 8...)
└───── family (m = general, c = compute, r = memory, t = burstable, i = storage)  + suffix letter:
        g = Graviton (ARM)   a = AMD   i = Intel   n = network   d = local NVMe   e = extra
```
| Series | Purpose | Examples |
|---|---|---|
| **T** | Burstable (CPU credits), dev/test, low-traffic | t3 (Intel), t3a (AMD), **t4g (Graviton)** |
| **M** | General purpose | m6i/m7i (Intel), m6a/m7a (AMD), m6g/m7g (Graviton) |
| **C** | Compute-optimized | c6i, c6a, c7g |
| **R** | Memory-optimized | r6i, r6a, r7g |
| **I** | Storage-optimized (NVMe) | i4i (Intel), **i4g (Graviton)** |

## 16.2 Graviton (ARM64)

| Pehlu | Detail |
|---|---|
| Kya | AWS ke apne **ARM-based** processors (Graviton2/3/4), instance suffix **`g`** |
| **Cost-performance** | AWS claims: generally **~20% kam hourly price** vs comparable x86 aur **better price-performance (up to ~40% claim)**. Workload par depend, benchmark karo |
| Energy | Zyada efficient |
| **Compatibility** | Software ka **arm64 build** chahiye, **AMI arm64** |
| Supported well | Java (OpenJDK aarch64), **Go** (`GOARCH=arm64`), Python (zyadatar wheels; native packages recompile), Node.js, Nginx, PostgreSQL, Redis, **ScyllaDB (AArch64 supported)** |
| Risk | x86-only binaries/AMIs, closed-source agents, native deps |

**Migration checklist:** (1) inventory karo kaunsi libs/binaries native hain (2) arm64 AMI/Docker multi-arch (3) CI mein arm64 build/test (`GOARCH=arm64`; Packer `instance_type = t4g.small` + arm64 base AMI) (4) staging par load test (5) ASG mein canary/rolling (6) rollback plan (x86 AMI).
> CI ke tools bhi arch-aware: jaise **Trivy ya Packer binary ka `Linux-ARM64` asset** (§6.2) agar agent Graviton ho.

**Best use:** stateless web/API tiers (Go/Java/Node), containers, microservices, caching, scale-out.

## 16.3 AMD instances

| Pehlu | Detail |
|---|---|
| Kya | **AMD EPYC** x86-64, suffix **`a`** (m6a, c6a, r6a, t3a, m7a) |
| Cost | Aam taur par Intel equivalent se **~10% sasta** (AWS claim; verify) |
| **Compatibility** | **x86-64 (amd64)** — Intel jaisa; **same AMI/binary**, migration lagbhag drop-in |
| Best | Intel se saste mein x86 chahiye, **kam migration risk**, general purpose |
| Note | Naye AMD (Zen 4, jaise m7a) mein AVX-512 bhi aata hai; purane (Milan-based m6a) mein nahi. **Instance family ke spec check karo** |

## 16.4 Intel instances

| Pehlu | Detail |
|---|---|
| Kya | **Intel Xeon** x86-64, suffix **`i`** ya koi suffix nahi (m5, m6i, m7i, c6i, t3) |
| Unique | **AVX-512** (vector instructions), Intel-specific **optimized libraries** (MKL/oneDNN), mature ecosystem, kuch software certified sirf Intel par |
| Cost | Comparison mein usually **sabse mehnga baseline** |
| Best | AVX-512/ML/HPC/crypto optimized workloads, **vendor-certified** software, maximum compatibility |

## 16.5 ⭐ Comparison (Graviton vs AMD vs Intel)

| Parameter | **Graviton (ARM)** | **AMD (x86)** | **Intel (x86)** |
|---|---|---|---|
| Architecture | **arm64** | x86-64 | x86-64 |
| Relative price | **Sabse sasta** (~20% kam) | ~10% < Intel | Baseline (sabse mehnga) |
| Price-performance | **Best** (workload par) | Accha | Theek |
| Compatibility | Rebuild/arm64 AMI chahiye | **Drop-in** | **Drop-in** |
| Migration effort | **Medium-High** | Low | None |
| AVX-512 | Nahi (ARM ke apne SVE/NEON) | Sirf naye (Zen 4) | **Haan** |
| Burstable | t4g | t3a | t3 |
| Best use | Stateless apps, Go/Java/Node, containers | Cost saving bina code change | Specialized/certified/AVX-512 |
| Risk | x86-only software | Kam | Kam |

## 16.6 AWS Pricing Calculator (step-by-step)

```text
1. calculator.aws → "Create estimate"
2. "Add service" → Amazon EC2 → Configure
3. Location type/Region: Asia Pacific (Mumbai)
4. Operating system: Linux ; Workload: constant/daily spike
5. Instance type: e.g. t3.small / t4g.small / t3a.small ; Quantity
6. Pricing strategy: On-Demand / Savings Plans (Compute / EC2 Instance) / Reserved
7. Storage (EBS gp3 size/IOPS), Data transfer (in/out)
8. Add Application Load Balancer, NAT Gateway (hours + GB processed), Route 53
9. Add RDS/others agar use ho
10. Review monthly + 12-month total → Save/Share estimate (link/PDF/CSV)
```
**Example estimate ka structure (OTMS dev):**

| Component | Count | Type | Pricing | Note |
|---|---|---|---|---|
| App EC2 (5 services × 2 AZ) | 10 | t3.small ya t4g.small | On-Demand | Graviton compare |
| ScyllaDB | 1-3 | i-series ya m | On-Demand | NVMe |
| PostgreSQL | 1 | m/r | On-Demand | gp3 |
| Redis | 1 | r/m | On-Demand | |
| ALB | 1 | - | hours + LCU | |
| NAT Gateway | 1 | - | hours + GB | **Alag line item, dhyan se** |
| EBS gp3, Data transfer | - | - | GB-month | |
| Route 53 | 1 zone | - | per zone + queries | |

**Savings tools:** **Savings Plans** (Compute SP flexible: Graviton/AMD/Intel sab par lagta hai), Reserved Instances, **Spot** (fault-tolerant jobs, CI agents), rightsizing (CloudWatch/Compute Optimizer), **instance scheduler** (dev ko raat ko band), gp2→gp3, VPC endpoints (NAT kam), delete unused (EIP, snapshots, AMIs), budgets + alerts (AWS Budgets, Cost Explorer, tags).

## 16.7 Manual infra comparison: direct servers vs ASG + instance type per component

| Component | Direct servers ya ASG? | Recommended family (dev/prod idea) | Kyun / Caveat |
|---|---|---|---|
| **Frontend** (Nginx static) | **ASG** | **Graviton** t4g/c7g | Stateless, arm64 Nginx + static, sasta |
| **Employee API** (Go) | **ASG** | **Graviton** | Go ka arm64 build aasaan (`GOARCH=arm64`) |
| **Salary API** (Java) | **ASG** | Graviton ya AMD | Java arm64 theek; JVM memory (t3.medium/m7g) |
| **Attendance API** (Python) | **ASG** | Graviton (wheels check) ya AMD | Native extensions (psycopg2) arm64 wheel check |
| **Notification Worker** | ASG (chhota) ya single | t4g.small | Low traffic worker |
| **ScyllaDB** | **Direct (fixed nodes)**, ASG nahi | **i-series NVMe** (i4i Intel / i4g Graviton) | Stateful, cluster membership; scaling controlled |
| **PostgreSQL** | **Direct** + replica (ya RDS) | m/r (Intel/AMD, ya Graviton) | Stateful, data volume |
| **Redis** | **Direct** (+Sentinel) ya ElastiCache | r-series (memory) | Memory-bound |
| **Jenkins/Sonar** | Direct | m/c (AMD saste) | SonarQube memory heavy |

**ASG ke saath architecture dhyan:** ek Launch Template ka AMI **ek hi architecture** ka hota hai; **mixed instances policy mein x86 aur ARM mix nahi** (separate ASG/template). Isliye migration = alag ASG + weighted/canary traffic.

> "Prevent future issues during scaling or maintenance" (backlog): AMI architecture match, per-component right size, ASG min/max limits, health checks ELB, patching via new AMI + Instance Refresh, DB ko manual+snapshot/backup plan.

## 16.8 Cost Optimization Q&A

🟢 **Q1. Graviton kya hai?** AWS ke ARM-based processors; suffix `g`; sasta aur energy-efficient.

🟡 **Q2. Graviton, AMD, Intel mein kab kaunsa?** Graviton: stateless/cloud-native workloads jahan arm64 build ho sakta hai (best price-performance). AMD: x86 chahiye par thoda sasta. Intel: AVX-512/certified/maximum compatibility.

🟡 **Q3. Graviton par migrate karte waqt kya dekhoge?** arm64 builds (Go `GOARCH`, Java aarch64, Python wheels), AMI arm64, CI arm64 testing, third-party agents, load test, rollback plan.

🔴 **Q4. ASG mein x86 aur ARM mix kar sakte ho?** Ek launch template/AMI ek architecture; alag ASG/launch template; mixed instances policy same architecture ke andar.

🔴 **Q5. Kaunse components ko ASG mein nahi rakhoge?** Stateful DBs (Scylla/Postgres/Redis): data, cluster membership; fixed instances + replication + backups, ya managed service.

🟡 **Q6. AWS Pricing Calculator kaise use karte ho?** (steps upar) service add → region/OS/type/pricing model → storage/data transfer → ALB/NAT/Route53 → total monthly/12-month → share.

🔴 **Q7. Cost kam karne ke top 5 tareeke?** Rightsizing, Graviton/AMD, Savings Plans/Spot (CI agents), dev instances schedule/stop, NAT/data-transfer/EBS/EIP/AMI-snapshot cleanup (aur tags + budgets).

🔴 **Q8. T-series ka catch?** Burstable CPU credits; sustained high CPU par throttle ya (unlimited mode mein) extra charge; steady load ke liye M/C series.

🧨 **Q9. NAT Gateway ka cost surprise kyun hota hai?** Hourly + per-GB processing; bahut outbound data (updates/ECR/S3) par bill; VPC endpoints, caching se kam.

🧨 **Q10. Savings Plan vs Reserved Instance?** SP commitment $/hour flexible (Compute SP family/region/OS badal sakta hai), RI specific instance attributes par; flexibility ke liye Compute Savings Plan.

---
# 17. 🛠️ Scenario / Troubleshooting Round (Mock Interview ka sabse tough hissa)

> Format: **Problem → Pehle kya check → Possible root causes → Fix → Prevention.** Interviewer dekhta hai ki tum **systematic** ho ya andhere mein teer chalate ho.

## 17.1 Systematic troubleshooting framework (har scenario par lagao)

```text
1. Symptom clear karo      → kya fail, kab se, kis environment mein, kya badla (change?)
2. Scope                   → ek job / saari jobs / ek agent / ek service?
3. Logs dekho              → Jenkins console, agent log, app log, journalctl, CloudTrail
4. Reproduce / isolate     → manually same command chalao, chhota test
5. Hypothesis → test       → ek time par ek cheez badlo
6. Fix + Verify            → fix ke baad dobara run
7. Prevent                 → monitoring/alert, doc, automation, test
```

## 17.2 Jenkins / Pipeline scenarios

| # | Scenario | Check | Root cause / Fix |
|---|---|---|---|
| 1 | **Pipeline "Waiting for next available executor"** | Agent online? label? executors? | Agent offline/label mismatch/executors kam → agent reconnect, executors badhao, stuck builds abort |
| 2 | **Agent offline** ("Connection refused / handshake") | Agent log, SSH/JNLP port, Java version, SG/NACL | Network/SG block, Java mismatch, agent.jar purana, credentials. Reconnect + fix |
| 3 | **Pipeline slow (30+ min)** | Stage timings (Stage View), cache | Dependencies baar-baar download → cache (`~/.m2`, `~/.npm`), parallel scans, shallow clone, bade agent, unnecessary stages skip |
| 4 | **Flaky tests** | Same commit par kabhi pass kabhi fail | Race/time/ordering/external dependency → mock/isolate, retry sirf temporary, quarantine, root cause fix |
| 5 | **Disk full on agent/controller** | `df -h`, workspace size | `cleanWs()`, `buildDiscarder`, artifacts retention, Docker/tool cache cleanup, log rotation |
| 6 | **`Permission denied` on sh script** | File mode | `chmod +x`, shebang, `noexec` mount, wrong user |
| 7 | **Credentials error `Could not find credentials entry`** | credentialsId, scope (folder/global) | ID typo, wrong scope, no permission |
| 8 | **GitHub webhook trigger nahi** | GitHub Recent Deliveries | URL/trailing `/github-webhook/`, firewall, wrong event, Multibranch scan |
| 9 | **`WorkflowScript: unable to resolve class`** | Library name/version | `@Library('x@v')` galat, library configure nahi, branch/tag missing |
| 10 | **Library change se saare pipelines fail** | Konsa version | Tag pin nahi tha → rollback tag, canary, PR review |
| 11 | **`NotSerializableException`** | CPS | Non-serializable object variable → `@NonCPS` ya scope chhota |
| 12 | **Quality Gate stage hang / timeout** | Sonar webhook | Webhook configure nahi/URL unreachable → webhook add, `timeout` rakho |
| 13 | **Cred scan false positive blocking** | Report finding | Allowlist/fingerprint; real secret ho toh rotate |
| 14 | **Trivy download fail** | Proxy/DNS/rate limit | Proxy env, mirror, cached binary |
| 15 | **ZAP scan hang / connection refused** | App up hua? port | Health wait loop, port mismatch, app crash (app.log), `timeout` |
| 16 | **Sonar scan "Not authorized"** | Token | Token expired/scope, `sonar.token`, project permission (Execute Analysis) |
| 17 | **JDK/Node version mismatch** | `java -version`, `node -v` | Tools config pin (`tools {}`), nvm/SDKMAN, `.nvmrc` |
| 18 | **Jenkins start nahi (plugin ke baad)** | `journalctl -u jenkins` | Broken plugin → remove jpi, rollback, restore backup |
| 19 | **Notification email nahi aaya** | SMTP config, post block | Host/port/TLS/credentials, `post` condition, spam |
| 20 | **Packer build fail** | SSH timeout, IAM | SG/subnet public IP, `ssh_username`, permissions |

## 17.3 SonarQube / Scan scenarios

| # | Scenario | Fix |
|---|---|---|
| 21 | Sonar server start nahi | `vm.max_map_count`, ulimit, Java 17, RAM; `es.log`/`web.log` |
| 22 | Quality gate fail on coverage | Coverage report import nahi hua (path/format: JaCoCo XML, `coverage.xml`, lcov) → report path property |
| 23 | "Project key already exists" | Naya key ya existing project delete/rename |
| 24 | Too many false positives | Quality profile tune, `sonar.exclusions`, issue "Won't fix/False positive" with comment |

## 17.4 AWS scenarios

| # | Scenario | Check → Fix |
|---|---|---|
| 25 | **Private instance internet nahi jaa raha** | Route table (`0.0.0.0/0 → NAT`), NAT GW state/EIP, SG outbound, **NACL ephemeral/443 rules**, DNS (`enableDnsSupport`) |
| 26 | **SSH nahi ho raha** | SG 22 source IP, NACL 22 + ephemeral return, public IP/IGW route, key `chmod 400`, username (ubuntu/ec2-user) |
| 27 | **ALB 502/503/504** | Target health, app port/SG (alb-sg → app), health check path, app logs, timeouts (502: bad gateway, 503: no healthy targets, 504: timeout) |
| 28 | **Target unhealthy** | Health path/port/code, app start slow (grace period), SG, security of NACL |
| 29 | **ASG instances loop mein terminate** | Health check grace, user-data fail, bad AMI, ELB health fail → Activity history |
| 30 | **Naye instance par app start nahi (user data)** | `/var/log/cloud-init-output.log` |
| 31 | **App ek subnet se DB tak nahi pahunch raha** | DB SG (source = app SG), NACL DB subnet rules, route local, DB bind address, port |
| 32 | **`AccessDenied` (IAM)** | Policy/explicit deny/SCP, correct role, `sts get-caller-identity`, Policy Simulator, CloudTrail |
| 33 | **Unexpected AWS bill** | Cost Explorer by service/tag: NAT data, idle EC2, unattached EIP/EBS, snapshots/AMIs, data transfer |
| 34 | **Route 53 domain resolve nahi** | NS delegation (registrar), record type/Alias, TTL propagation, `dig`/`nslookup` |
| 35 | **HTTPS cert error ALB par** | ACM cert region/domain, listener cert attach, DNS validation |
| 36 | **Terraform apply "already exists"** | State mein nahi (manual-created) → `import`; ya naam conflict |
| 37 | **Terraform destroy fail (dependency)** | Resource dependency (ENI, SG in use) → pehle dependents hatao / `depends_on` |

## 17.5 Design questions (R5)

**D1. Ek CI platform design karo (10 teams, 50 repos).**
> Controller (HA/backup, IaC se: Ansible+JCasC), dynamic/ephemeral agents (label based, right-sized), Shared Library (versioned) se standard pipelines, SonarQube central + Quality Gates, secrets Credentials/Vault, SSO + RBAC, webhooks + Multibranch, artifact repo (Nexus), notifications, monitoring (Prometheus plugin), backup `JENKINS_HOME`, cost control (idle agents scale-to-zero).

**D2. Secure CI/CD pipeline ke layers batao.**
> Commit sign-off → secret scan → SAST (Sonar) → SCA (dependency+licence) → unit tests → artifact signing/SBOM → DAST on test env → image/AMI scan → approval → deploy; sab stages policy-gated.

**D3. OTMS ko AWS par production-ready kaise banaoge (ASG + ALB)?**
> Multi-AZ VPC (public/private/DB), ALB (HTTPS/ACM) + listener rules, ASG per service (golden AMI via Packer), SGs tiered, DBs private (Scylla cluster, Postgres replica, Redis Sentinel), Route 53 alias, IaC (Terraform modules), config (Ansible roles), CI/CD (Jenkins + shared library), monitoring/alerts, backups/DR.

**D4. Rollback strategy?**
> Immutable AMIs (purana AMI ke launch template version par wapas, Instance Refresh), DB migrations backward-compatible, blue/green ya canary ASG, feature flags.

---

# 18. Behavioral Round + Demo Preparation

## 18.1 Behavioral sawal (STAR format)

| Sawal | Kaise answer do |
|---|---|
| Sabse challenging task? | Ek technical story (licence scanning ya Go pipeline) + learning |
| Koi galti jo tumne ki? | Honest galti (jaise pinned version na rakhna), kya sudhaara, prevention |
| Teammate/counterpart se disagreement? | Data/doc se resolve, cross-review, respectful |
| Deadline pressure mein kya karte ho? | Prioritize (must-have stages pehle), scope clearly communicate, demo-ready MVP |
| Naya tool jaldi kaise seekhte ho? | Official docs → chhota POC → hands-on → doc likhna |
| Documentation kyun zaroori? | Reproducibility, onboarding, reviewer demo |
| Ek feedback jo mila? | Concrete example + change |

## 18.2 "Demo to Pre & L0 Reviewers" — checklist

**Jenkins setup demo:**
- [ ] Authentication: login/logout, anonymous blocked
- [ ] Authorization: Dev/QA (build-only) vs DevOps (all) — 3 users se live
- [ ] Plugins: list + install method(s) explain
- [ ] **Ansible**: playbook run → `changed` summary, dobara run → `changed=0` (idempotency)
- [ ] JCasC file dikhao

**Pipeline demo (har style):**
- [ ] Jenkinsfile structure (Declarative/Scripted/Library call) explain
- [ ] **Stage execution flow** (Stage View/Blue Ocean) — sequential/parallel/skipped
- [ ] Pass run + **intentional fail** run (secret/test fail) → notification dikhao
- [ ] Reports (HTML/JUnit/coverage/ZAP/licence) archive
- [ ] **Resource usage**: timeout, cleanWs, cache, parallel, discarder explain

**AWS infra demo:**
- [ ] Diagram dikhao, har component naam se (explicitly)
- [ ] **Destroy & create** live (VPC skeleton)
- [ ] ASG: instance terminate → self-heal; ALB path routing curl
- [ ] SG/NACL reasoning
- [ ] Supporting script/Terraform repo mein submit

**Docs demo (Terraform, Ansible design, Cost):** template follow, diagram, comparison table, recommendation.

## 18.3 Reviewer ke "gotcha" sawal (pehle se taiyar raho)

- "Ye stage ko parallel kyun nahi kiya?" → dependency/resource trade-off
- "Agar ye step fail ho toh pipeline kya karegi?" → failure policy (fail vs unstable)
- "Credentials kahan hain?" → Jenkins Credentials, masked
- "Ye script idempotent hai?" → show re-run
- "Isse production mein kaise le jaoge?" → HA, backup, SSO, Terraform, monitoring

---

# 19. ⚡ Rapid-Fire (ek line ke jawab)

| Sawal | Jawab |
|---|---|
| Jenkinsfile kahan rehti hai? | App repo ke root mein (pipeline-as-code) |
| Declarative ka root block? | `pipeline { }` |
| Scripted ka root? | `node { }` |
| Shared library load? | `@Library('name@version') _` |
| Library folders? | `vars/`, `src/`, `resources/` |
| Build result states? | SUCCESS, UNSTABLE, FAILURE, ABORTED, NOT_BUILT |
| Parallel stage fail-fast? | `failFast true` |
| Credentials binding? | `withCredentials([...])` / `credentials('id')` |
| Cleanup workspace? | `cleanWs()` |
| Plugin CLI tool? | `jenkins-plugin-cli` |
| Jenkins config as code? | JCasC (`jenkins.yaml`) |
| Jenkins initial password? | `/var/lib/jenkins/secrets/initialAdminPassword` |
| RBAC plugin? | Role-based Authorization Strategy |
| Secret scan tools? | Gitleaks, TruffleHog, detect-secrets |
| Licence scan tool (tumhara)? | Trivy `--scanners license` |
| DCO sign-off command? | `git commit -s` |
| Signed commit command? | `git commit -S` |
| SAST vs DAST? | Code static vs running app |
| DAST tool? | OWASP ZAP |
| ZAP safe CI mode? | Baseline (passive) |
| Java bugs tool? | SpotBugs |
| Java coverage? | JaCoCo |
| Python security lint? | Bandit |
| Python dep scan? | pip-audit |
| Go bugs tools? | `go vet`, staticcheck, `-race`, gosec |
| Go vuln scan? | `govulncheck` |
| npm dep scan? | `npm audit` |
| CI mein npm install? | `npm ci` |
| Sonar gate step? | `waitForQualityGate abortPipeline: true` |
| Sonar needs kernel param? | `vm.max_map_count=262144` |
| AMI tool? | Packer |
| SG stateful? | Haan |
| NACL stateful? | Nahi (stateless) |
| NACL default (custom)? | Deny all |
| Ephemeral ports? | 1024-65535 |
| Reserved IPs per subnet? | 5 |
| NAT GW kahan? | Public subnet (+EIP) |
| IGW route? | `0.0.0.0/0 → igw` (public) |
| ALB layer? | L7 |
| NLB layer? | L4 |
| Alias vs CNAME? | Alias apex par chalta hai |
| ASG health type with ALB? | ELB |
| IAM role vs user? | Role = temporary creds |
| Policy eval? | Explicit deny > allow > implicit deny |
| Terraform state? | Code ↔ real infra mapping |
| Terraform module? | Reusable package |
| `count` vs `for_each`? | Index vs key (for_each stable) |
| Ansible role dirs? | tasks, handlers, defaults, vars, templates, files, meta |
| Ansible idempotent proof? | Re-run `changed=0` |
| Graviton suffix? | `g` (ARM64) |
| AMD suffix? | `a` |
| Intel unique feature? | AVX-512 |
| Cheapest generally? | Graviton |
| Drop-in cheaper x86? | AMD |
| Scylla ko LB? | Nahi (token-aware driver) |

---

# 20. Cheat Sheets

## 20.1 Jenkins pipeline syntax

```groovy
pipeline {
  agent { label 'linux' }                       // ya agent none
  options { timestamps(); timeout(time: 30, unit: 'MINUTES'); disableConcurrentBuilds()
            buildDiscarder(logRotator(numToKeepStr: '10')); skipDefaultCheckout() }
  environment { TOKEN = credentials('id') }
  parameters  { string(name: 'BRANCH', defaultValue: 'main') }
  triggers    { githubPush() }
  tools       { maven 'Maven-3.9'; jdk 'JDK17' }
  stages {
    stage('X') {
      when { branch 'main' }
      steps { sh '...' ; script { ... } }
      post  { always { junit '**/*.xml' } }
    }
    stage('Parallel') { failFast true; parallel { stage('A'){steps{sh 'a'}} stage('B'){steps{sh 'b'}} } }
    stage('Approve')  { steps { input message: 'Deploy?' } }
  }
  post { always { cleanWs() } failure { notifyPipeline(status:'FAILURE') } }
}
```
```groovy
// Scripted
node('linux') {
  try { stage('A') { sh 'a' } }
  catch (e) { currentBuild.result = 'FAILURE'; throw e }
  finally { cleanWs() }
}
// Useful steps
checkout scm ; archiveArtifacts artifacts: 'x/**' ; junit '**/*.xml' ; stash name:'s', includes:'bin/**' ; unstash 's'
catchError(buildResult:'SUCCESS', stageResult:'UNSTABLE') { sh '...' } ; unstable('msg') ; error('msg')
withCredentials([string(credentialsId:'x', variable:'T')]) { sh 'echo masked' }
```

## 20.2 Scanning tools quick commands

```bash
gitleaks detect --source . --report-path gl.json --exit-code 1 --redact
trufflehog git file://. --only-verified --fail
trivy fs --scanners license,vuln,secret --severity HIGH,CRITICAL --exit-code 1 .
npm ci && npm audit --audit-level=high ; pip-audit -r requirements.txt ; govulncheck ./...
mvn -B clean verify ; mvn spotbugs:check ; mvn org.owasp:dependency-check-maven:check
bandit -r . -f json -o bandit.json ; flake8 . ; pylint app
golangci-lint run ; go vet ./... ; staticcheck ./... ; gosec ./... ; go test -race -cover ./...
zap.sh -cmd -quickurl http://localhost:PORT -quickout $PWD/zap.html
packer init . && packer validate . && packer build .
git commit -s ; git verify-commit <sha>
```

## 20.3 AWS CLI quick

```bash
aws sts get-caller-identity
aws ec2 describe-instances --filters Name=tag:Environment,Values=dev --query 'Reservations[].Instances[].[InstanceId,State.Name,PrivateIpAddress]' --output table
aws ec2 create-vpc / create-subnet / create-internet-gateway / create-nat-gateway / create-route-table
aws ec2 create-security-group ; aws ec2 authorize-security-group-ingress --group-id sg --protocol tcp --port 8082 --source-group alb-sg
aws ec2 create-network-acl-entry --ingress --rule-number 100 ...
aws elbv2 describe-target-health --target-group-arn <arn>
aws autoscaling describe-scaling-activities --auto-scaling-group-name <asg>
aws iam create-user / create-group / attach-group-policy / create-role
aws route53 list-resource-record-sets --hosted-zone-id <id>
```

## 20.4 Terraform / Ansible quick

```bash
terraform fmt ; terraform validate ; terraform init ; terraform plan -out=tfplan ; terraform apply tfplan ; terraform destroy
terraform state list ; terraform import <addr> <id> ; terraform output
ansible-playbook -i inv site.yml --syntax-check | --check --diff | --limit host | --tags t
ansible-lint ; yamllint . ; molecule test ; ansible-vault encrypt_string 'secret'
```

## 20.5 Top 15 baatein (interview se pehle)

1. **Declarative = structured/readable, Scripted = flexible, Shared Library = reusable.** Real mein Declarative + Library.
2. Stage order **fail-fast**: sign-off → secrets → build → tests → analysis → scans → package → DAST → AMI → notify.
3. **SAST** (code) vs **DAST** (running app) vs **SCA** (dependencies).
4. **Jenkins authN (realm) vs authZ (strategy)**; RBAC: Dev/QA = Job/Build, DevOps = Administer.
5. Plugins: **jenkins-plugin-cli / Ansible / JCasC**, pinned versions; JCasC plugin install nahi karta.
6. Resource optimization: `timeout`, `cleanWs`, cache, parallel, `agent none`+`input`, discarder, shallow clone.
7. Licence scan: GPL/AGPL copyleft risk; Trivy binary workspace mein (Docker nahi), version pin.
8. Commit sign-off: **`-s` (DCO text) vs `-S` (cryptographic)**.
9. AMI = Packer, sirf `main` par; old AMI cleanup.
10. **SG stateful/instance-level/allow-only; NACL stateless/subnet-level/allow+deny, ephemeral 1024-65535**.
11. Public subnet = IGW route; private = NAT; NAT cost = hourly + per-GB.
12. ALB (L7, listener rules, path routing) vs NLB (L4, DB).
13. Terraform **module vs static**: repeat = module, one-off = static; state remote + lock.
14. Ansible role design: single responsibility, defaults vs vars, handlers, idempotency, Vault.
15. Graviton (ARM, cheapest, rebuild needed), AMD (cheaper x86, drop-in), Intel (AVX-512, baseline); **stateless → ASG, stateful DB → fixed**.

---

# 21. Notes / Assumptions (Honest)

| # | Note |
|---|---|
| 1 | Ye guide **backlog (Jira table) + general DevOps knowledge** par based hai. Tumhare repos ke asli code/Jenkinsfile mere paas nahi the, isliye snippets **illustrative** hain; apne implementation se match karke edit karo (`✏️`). |
| 2 | **"Commit Sign off"** ka matlab ticket mein explicit nahi; DCO (`-s`) aur GPG (`-S`) dono cover kiye hain. |
| 3 | **"AMI" stage** ko Packer-based bake maana hai (alternative `create-image`). |
| 4 | **"Bugs analysis"** aur **"Static code analysis"** ko alag stages maana hai (backlog bhi alag rakhta hai). |
| 5 | **DAST** ke liye OWASP ZAP maana hai (Docker ke bina bhi chalne wala tareeka diya hai, kyunki is project mein Docker avoid ho raha tha). |
| 6 | Tool versions/flags (Gitleaks, Trivy, Packer, SonarQube, Terraform) **time ke saath badalte hain**; interview/demo se pehle `--help`/official docs se verify. |
| 7 | AWS prices/specs (Graviton/AMD/Intel claims ~20%, ~10%, ~40%) AWS ke public claims par based **approximate** hain; exact numbers **AWS Pricing Calculator** se. |
| 8 | Ports: OTMS ke ports docs mein inconsistent the (Sprint-01 §3.5); infra mein ek final mapping fix karo (Employee 8080, Attendance 8081, Salary 8082, Notification 5000). |
| 9 | Tumhare ⭐ tickets ke STAR answers **template** hain; apna asli experience, challenges aur numbers (kitne minutes, kitne repos) jod do. |
| 10 | Counterpart ke naam (Amrendra, Rahul, Vikas, Yogesh, Harsh, Mansoor) sirf backlog se liye hain; unka role "cross-review" maana hai. |
| 11 | Sprint-3 backlog ke kai tickets dusre teammates ke hain (Cost optimization docs, Terraform static/module docs, Ansible role designs); unke asli docs nahi the, isliye content general knowledge se hai. |

---

<p align="center">

**🎤 Sprint-3 • CI Implementation • AWS Dev Infra • Terraform • Ansible Roles • Cost Optimization • Mock Interview Ready**

</p>
