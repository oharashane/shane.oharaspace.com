## Shane OHara    
**shane** _at_ **oharaspace** _dot_ com

Principal engineer with 20 years in production software and 10 in technical leadership. Built an invoice extraction and matching engine that became shared services across the company and led to a patent. Now builds AI agent tooling that runs deployments with a human approving the critical steps.

Has managed teams, owned a card-payments platform and works well with customers, support, and security teams. US Air Force veteran with a cyber operations background.

## Experience
### Bottomline · Remote (Colorado)
#### _Principal Software Engineer (Feb 2025 – present)_

##### AI agent platform for deployment operations (Jul 2026 – present)
* Build conversational agent tools that let operations staff create and deploy hotfixes, stand up pull-request environments, create tenants and upgrade instances in plain language, with explicit human confirmation before any production change.  
* Built a test harness with faked dependent services (xUnit) so agent dialogs are tested without touching real environments.  
* Prototyped exposing the same tools over Model Context Protocol so a coding assistant can drive them; evaluated Microsoft Agent Framework and Copilot Studio as alternatives.  
* Reviewed the inherited codebase for security and code quality and wrote the remediation list: secrets handling, CORS, command construction and dependency scanning.  
* Wrote the developer onboarding guide for the platform.

##### Technical lead, card-payments platform (Feb 2025 – Jul 2026)
* Took over technical leadership of a legacy ASP.NET payments platform, in production since 2007, within two months, recording and documenting the outgoing lead's knowledge.  
* Implemented Visa Message Level Encryption with certificates loaded from a secrets vault, from sandbox through production.  
* Built SAML single sign-on for EntraID/AzureAD through Keycloak for a banking client and took it through testing to production.  
* Closed PCI and penetration-test findings: secure cookies, vertical and horizontal privilege escalation, XSS and HTML injection, and password policy. Verified fixes with Burp, Veracode and Black Duck.  
* Planned and ran disaster-recovery tests and wrote the continuity documents clients required.  
* Added OpenTelemetry, Prometheus and structured logging; created UI test suite (Selenium and Playwright).  
* Integrated and deployed a C\# email-delivery microservice (Kubernetes, Helm, Keycloak, ActiveMQ/Artemis message queues) for a pay-by-link product.

### SWIVEL (SWBC)
#### _Principal Software Engineer &nbsp; (May 2024 – Jan 2025)_
* Technical lead for an agile team building payments software in C\#/.NET.  
* Led migration of legacy services from .NET Framework to .NET 8; ran monthly releases and hotfixes.

### Bottomline Technologies 
#### _Software Engineering Manager &nbsp; (Nov 2020 - May 2024)_
* I led a cross-functional team of 15 where 6 of the senior engineers are direct reports
* I enjoyed writing code and troubleshooting (and fixing!) bugs, but had mostly moved to a mentorship role overseeing progress across 3 development projects for which I am responsible
* We had bugs like all software products that actually get used, but our stability, agility, and capabilities have become an example in the company
* Enforcer for keeping things simple, avoiding over-engineering while also avoiding too much technical debt; some debt is inevitable but it must be managed!
* I had excellent working relationships with our Product, DevOps, IT, Support, Security, PreSales, UI/UX Design teams, and senior management
* Pretty good at translating technobabble to VP-speak, and vice versa
* We followed some agile methodology but I try to keep things light and loose; some structure is needed but too much can kill productivity, creativity, and happiness of the team

#### _Software Architect and Tech Lead &nbsp; (Dec 2016 - Nov 2020)_
* Lead Architect for a new Invoice Automation SaaS product from scratch
* C# ASP.NET Core (since beta versions and now to 6.0), and a little Java
* Became Subject Matter Expert in Accounts Payable, Invoicing
* Developed Invoice OCR/Extraction engine, with line/table extraction and line matching to Purchase Orders
* KeyCloak AuthZ/AuthN with AzureAD SSO integration and Okta
* Postgres databases; queries, indexing, performance tuning, partitioning, data migrations, and liquibase schema versioning
* Dynamics 365 ERP integration with OData+Rest
* First version was located in the UK and based on Windows Virtual Machines, led effort to containerize and run on kubernetes cluster with RHEL
* Led critical data migration work moving live customers with minimal downtime to new platform
* Led most scheduled deployments, patches, and hotfixes
* Led most troubleshooting sessions for the craziest bugs and support cases, while cross-training our support engineers and documenting common scenarios
* Serilog and ELK+APM stack for structured, queryable logging - Elastisearch, Logstash, Kibana
* Jenkins and Gitlab Continuous Integration and Continuous Deployment
* Our OCR engine, Extraction engine, PDF parsing capabilities, and ERP data matching algorithms each became reusable microservices shared by other products and projects in the company (by popular demand)
* Some of those extraction and matching capabilities led to a patent (more info at the bottom) where myself and another developer are listed as inventors

#### _Senior Software Engineer &nbsp; (Oct 2012 - Dec 2016)_
* The Invoice Automation project we created at 5280 Solutions was split out (amicably) into its own startup company for a while, and then was acquired by Bottomline Technologies
* Instead of being a flexible framework for client engagements, we put real engineering work into making it a scalable, reusable product
* Led the efforts to add unit tests, automated UI tests, reliable installers, code documentation, troubleshooting guides, and other "productizing" work
* Developed a few small services automating and solving the biggest pain points
* Designed iOS mobile app for invoice approvals, and developed the C# backend

### 5280 Solutions
#### _Software Developer &nbsp; (Jun 2010 - Oct 2012)_
* C# ASP.NET development, my first significantly sized web application codebase, for which I later became the lead developer
* Invoice automation, workflow design
* Finance ERP integrations: JDE, Dynamics AX, and GP
* Also SharePoint integration and reporting, but I won't be doing that again so don't ask 
* Requirements analysis, consulting, and technical support for our biggest client

### Booz Allen Hamilton
#### _Senior Technical Consultant &nbsp; (Jan 2008 - Jun 2010)_
* Worked with the US Army for a while at Fort Sam Houston, IMCOM West (at the time) revamping their website
* Then back to Lackland AFB, this time helping with network defense
* Wrote network scanning software that was used on many Air Force bases to detect vulnerabilities and intrusions
* Targeted scanners for file system, memory, and Windows Registry
* Lead a project to test this software, using a thousand virtual machine network using VMware ESX
* Built another virtual machine network using "[HoneyMonkey](https://en.wikipedia.org/wiki/HoneyMonkey)" technology for researching browser exploits

### United States Air Force
#### _Computer Programmer &nbsp; (Dec 2003 - Dec 2007)_
* On Lackland AFB, near Air Intelligence Agency, there was a group called AFIWC (Air Force Information Warfare Center), now called [688th Cyberspace Wing](https://en.wikipedia.org/wiki/688th_Cyberspace_Wing)
* Information System Security Office for a while, then moved to the Information Operations division where we tested, analyzed cyber warfare tools
* Ran classes, trained operators in what these tools can do and how they work
* Learned ASP.NET and C# for an internal-only catalog of those tools
* Studied buffer overflows, sql injection, rootkits, and network scanners
* Went to Black Hat and Defcon in 2006 and stood up when they asked everyone who worked for the gov't to rise
* PT (Physical Training) leader
* President of the Airman Council in our org; we threw some fun events and helped the younger enlisted members adjust to military life
* Twice recipient of Division "Airman of the Year" award: 2005, 2006

## Independent AI work
* Built and run a self-hosted platform of 16 MCP servers that AI assistants use as tools, covering running data, a coin collection catalog, game servers and home projects. Assistants propose new tools, a human approves them, and each area has its own web app.  
* Built the platform, a browser-based 3D physics sandbox game and several smaller apps with coding agents, designing and reviewing the work.

## Technical skills
* **AI engineering:** agent tooling, MCP servers, human-in-the-loop approval design, coding agents (Claude Code, Codex, GitHub Copilot), Microsoft Agent Framework  
* **Document AI:** OCR, extraction, line and table matching, ERP integration  
* **Languages and platforms:** C\#/.NET, Python, Java, JavaScript; Azure, Cloudflare, Kubernetes, Helm, Docker, Linux  
* **Security and operations:** Keycloak, SAML single sign-on, Veracode, Burp, OpenTelemetry, Prometheus, disaster recovery

## More about me
* Patent in 2021: [Partial perceptual image hashing for invoice deconstruction](https://patents.google.com/patent/US20210110447A1/en)
* Military Service: US Air Force Computer Programmer 3C0X2. Enlisted Senior Airman E-4 rank. Had TS/SCI clearance but it *expired* in 2012
* Education: Bachelor's Degree in [Computer Science from Park University](https://www.park.edu/academics/explore-majors-programs/information-computer-science-degree/).  Started my degree at Texas A&M, but then joined the Air Force, where I finished my degree at Park
* Round Rock High School, Cross Country and Track teams. Our CC team went to the State championships in Texas in 1999 and 2000. My 5k PR was 16:21, and my 1600m PR is 4:34.  I still occasionally run trail races around Colorado but quite a bit slower now 😅
* I've run some small websites: for a couple local bands in the late 1990s, and one for a bar in Austin TX called Graffiti's around 2002
* I used to build my own computers for years, but it's become a kind of lost art, MacBooks and iMacs are just so nice now
* I usually like two spaces between sentences, the oxford comma, and think that punctuation should stay out of quotations unless really part of the quote, like "this".
  
* LinkedIn: <https://www.linkedin.com/in/shanerohara>
  
* Personal Website: <https://shane.oharaspace.com>

✌️
