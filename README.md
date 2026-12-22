# Jordan Nandjo

DevOps and platform engineer in Yaoundé, Cameroon. My work starts after the commit: the pipeline, the scans, the deploy, and the monitoring once the thing runs in production.

I have been a Linux infrastructure engineer at KATALYS S.A. since December 2026. Before that, at the PKFokam Research Center, I was a DevOps engineer on SARA, Afriland First Bank's mobile banking app, and tech lead on KANU. KCNA certified (CNCF, August 2026).

Portfolio and case studies: [mcjordan.cloud](https://mcjordan.cloud)

## Selected work

### SARA, Afriland First Bank

One security job in three was failing on SARA's Java services. I pulled 3,365 jobs from the GitLab API to sort the failures by cause, then mirrored the Trivy image internally and served its vulnerability databases from the package registry. The job went from 107 failures out of 314 to none out of 21, and its median time from 706 s to 424 s. [Case study](https://mcjordan.cloud/en/work/sara/)

### KANU, Think Tank Africa

Tech lead and architect in a team of seven. Microservices that talk through RabbitMQ behind a Spring Cloud Gateway, the same six-stage GitLab CI on all eight repositories, then Prometheus, Loki, Tempo and Alertmanager: 14 targets watched in production and 26 alert rules emailed to the team. [kanuthinktank.africa](https://kanuthinktank.africa) · [case study](https://mcjordan.cloud/en/work/kanu/)

### mcjordan.cloud

My portfolio is also a running system. Each push to main goes through lint, Lighthouse, gitleaks and Trivy, becomes a cosign-signed image on GHCR, and is deployed to my VPS with an automatic rollback if the new build does not answer. Blackbox probes feed Prometheus, and the home page shows the trace of the last deploy. [Source](https://github.com/Mc-Jordan/portfolio-jordan)

### SchoolCam

A personal SaaS project for schools: nine Spring Boot microservices, each school isolated by PostgreSQL Row Level Security, Kafka events sent through a transactional outbox to idempotent consumers, OpenTelemetry traces, and the infrastructure in Terraform. [Case study](https://mcjordan.cloud/en/work/schoolcam/)

### Client apps

Fifteen apps in production for clients in Cameroon, several of them on a VPS I administer. Among them, Mike Shipping (air freight from China to Cameroon, with automated backups), Yannick Design Shoes (stock management, signed Android APKs with over-the-air updates) and DOMAF (a music festival's creativity contest). Each app runs in its own containers behind one nginx, with Let's Encrypt certificates renewed automatically. [Case study](https://mcjordan.cloud/en/work/freelance/)

## Tools

- CI/CD: GitLab CI, GitHub Actions, Nexus, SonarQube
- Containers: Docker, Docker Compose, Kubernetes
- Infrastructure: Linux, nginx, Terraform
- Observability: Prometheus, Grafana, Loki, Tempo, Alertmanager, OpenTelemetry
- Supply chain: Trivy, gitleaks, cosign
- Backend: Java, Spring Boot, RabbitMQ, Kafka, PostgreSQL

## Earlier projects

Java and Spring Boot applications from my training years: [portail-stages](https://github.com/Mc-Jordan/portail-stages) (internships, with a Next.js front end), [mediclinic](https://github.com/Mc-Jordan/mediclinic), [gestion-notes-etudiants](https://github.com/Mc-Jordan/gestion-notes-etudiants), [portail-inscription](https://github.com/Mc-Jordan/portail-inscription) and [forum-de-discussion](https://github.com/Mc-Jordan/forum-de-discussion).

## Contact

- [mcjordan.cloud](https://mcjordan.cloud)
- [LinkedIn](https://www.linkedin.com/in/jordan-nandjo)
- [jordannandjo11@gmail.com](mailto:jordannandjo11@gmail.com)

Yaoundé, Cameroon (UTC+1). Open to remote work.
