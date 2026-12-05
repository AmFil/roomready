# RoomReady Final Project

RoomReady gave approved users one shared place to report classroom equipment problems and track them as Open, Working or Resolved.

## Find the five components

### 1 RoomReady Business Project

[PDF](01%20Business%20Project/RoomReady%20Business%20Project.pdf) and [Word](01%20Business%20Project/RoomReady%20Business%20Project.docx)

One page covering the organization, problem, deployed tool, cloud strategy and team contributions.

### 2 RoomReady Pipeline

[PDF](02%20CI%20CD%20Pipeline/RoomReady%20Pipeline.pdf) and [Word](02%20CI%20CD%20Pipeline/RoomReady%20Pipeline.docx)

The build and release explanation, pipeline diagram, successful run screenshot and exact source configuration.

[Workflow YAML](02%20CI%20CD%20Pipeline/config/.github/workflows/release.yml) and [Docker configuration](02%20CI%20CD%20Pipeline/config/deployment/Dockerfile). The config folder also contains image exclusions, application source, package versions and tests.

### 3 RoomReady Governance Policy

[PDF](03%20Governance%20Policy/RoomReady%20Governance%20Policy.pdf) and [Word](03%20Governance%20Policy/RoomReady%20Governance%20Policy.docx)

A two page policy covering framework choices, identity, service permissions, retention and incident response.

### 4 RoomReady Secure Infrastructure

[PDF](04%20Secure%20Infrastructure/RoomReady%20Secure%20Infrastructure.pdf) and [Word](04%20Secure%20Infrastructure/RoomReady%20Secure%20Infrastructure.docx)

The authentication flow, IAM settings, genuine API audit screenshot and completed security checks.

[IAM and federation settings](04%20Secure%20Infrastructure/settings/iam-and-federation.yaml), [security checklist](04%20Secure%20Infrastructure/evidence/security-checklist.csv) and [authenticated API result](04%20Secure%20Infrastructure/evidence/publisher-rollback-call.json).

### 5 RoomReady Traffic and Scaling

[PDF](05%20Traffic%20and%20Scaling/RoomReady%20Traffic%20and%20Scaling.pdf) and [Word](05%20Traffic%20and%20Scaling/RoomReady%20Traffic%20and%20Scaling.docx)

The routing diagram, measured traffic scenario, scaling limits, results and improvement findings.

[Request results](05%20Traffic%20and%20Scaling/evidence/traffic-request-results.csv), [simulation summary](05%20Traffic%20and%20Scaling/evidence/traffic-summary.json) and [deployed configuration](05%20Traffic%20and%20Scaling/settings/cloud-configuration.yaml).

## Open the project

[RoomReady application](https://roomready-et53s35jvq-uc.a.run.app/) requires an approved team Google account. The public repository link does not grant app access. The reports and included evidence can be reviewed without a cloud login.

[Team source repository](https://github.com/AmFil/roomready) contains the maintained application. The included configuration snapshot matches commit `122f424653de4f1c0df7be9d965b6191c87f4bad`. Cloud settings are observed configuration records rather than deployment templates. No credentials are included.

The pipeline deployed a candidate and checked its readiness through the Google API. Approved browser checks through IAP happened separately. The traffic report includes thirty measured application requests and the earlier split, promotion and rollback exercise. It does not claim a heavy load capacity test.

## Team

Kameron Moshier handled Coordination and Delivery. Brady Schow handled Application. Brayden Grant handled Platform. Paul Christiansen handled Security. Carter Pugh handled Verification.

## Individual submission

Kameron Moshier is the designated team submitter. Each member submits their own confirmation and reflection in Canvas. Include all five names, who submitted the team link, your own contribution this week and what you learned across the semester readings, labs, project work and Scrum roles. Explain specific examples in your own words.

The shared package covers the five technical deliverables. The presentation recordings and slide deck are separate presentation work.
