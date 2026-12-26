# Security Incident Response Automation

**Hemadharshini** · AWS Cloud Security

![AWS Security Hub](https://img.shields.io/badge/AWS-Security%20Hub-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![EventBridge](https://img.shields.io/badge/AWS-EventBridge-3F8624?style=flat-square)
![Python](https://img.shields.io/badge/Lambda-Python%203.12-3776AB?style=flat-square&logo=python&logoColor=white)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
[![Interactive Architecture](https://img.shields.io/badge/Interactive-Architecture-8b5cf6?style=flat-square)](architecture.html)

Follow four security findings from detection to an alert. The local demo shows how an EC2 mining alert, public SSH access, an exposed S3 bucket, and a missing MFA setting lead to different responses.

[Quick start](#quick-start) · [Demo gallery](#demo-gallery) · [Architecture](#architecture) · [Tests](#validation-and-testing) · [Runbook](docs/RUNBOOK.md)

![Animated triage of four sample findings by severity and response](assets/triage.gif)

## Problem

A public SSH rule and a missing MFA setting both need attention. Should the response system change a resource immediately or send the finding to an analyst? The answer depends on the severity and the resource involved.

## Solution

The local simulator reads sample Security Hub events, runs the Python classification and remediation handlers, and records notifications through an in-memory AWS client. The dashboard reads the resulting incident history from `console/data/incident-state.json`.

| Sample finding | Severity | Simulated response | Time |
| --- | --- | --- | ---: |
| EC2 instance contacts a mining pool | Critical | Assign a quarantine security group and request an EBS snapshot | 1.85 s |
| Security group allows public SSH | High | Revoke public ingress on port 22 | 1.55 s |
| Public S3 bucket | High | Enable S3 Block Public Access | 1.55 s |
| Missing IAM MFA | Medium | Notify the team without changing the account | — |

**Local results** — Three containment actions, four simulated SNS alerts, and an average of **1.65 seconds** across the three contained incidents. The simulator supplies these timings. They do not measure live AWS performance.

## Quick start

Run these commands from the repository root with Python 3.12. The local demo uses the Python standard library and needs no AWS credentials. On Windows, you can replace `python3` with `py -3`.

```bash
python3 scripts/simulate_incident.py
python3 -m http.server 8080 --bind 127.0.0.1 --directory console
```

Open the [local incident console](http://127.0.0.1:8080/) and select a finding to inspect its severity and recorded actions. Stop the server with Ctrl+C. To refresh the data without playback delays, run `python3 scripts/simulate_incident.py --fast` and reload the console.

## Demo gallery

### Console and architecture walkthrough

![Walkthrough of the incident console and architecture explorer](docs/demo.gif)

### Critical incident response

The EC2 example shows the order of the containment steps, from the initial GuardDuty finding through the SNS notification.

![Five stages of the simulated EC2 response](assets/ec2-response.gif)

### Terminal replay

![Simulator output for all four findings and the final summary](assets/demo.gif)

### Response summary

![Three incidents contained and one routed for review, with an alert for each](assets/outcomes.gif)

<details>
<summary>View the dashboard and terminal screenshots</summary>

#### Incident dashboard

![Local incident dashboard](assets/console-dashboard.png)

#### Terminal output

![Hemadharshini’s local simulation output](assets/terminal-workflow.png)

</details>

## Architecture

Open [architecture.html](architecture.html) locally in a browser to explore the workflow, or read the [component guide](architecture.md).

[![Security incident response architecture](docs/architecture.svg)](architecture.html)

## AWS services and implementation

| Component | Role in this repository |
| --- | --- |
| Security Hub | Supplies the finding format used by the sample events |
| EventBridge | Filters new findings by severity in the Terraform configuration |
| Lambda | Provides Python handlers for classification, remediation, and notification |
| EC2 and S3 | Represent the resources targeted by the containment examples |
| SNS | Delivers notifications through a topic and email subscription in the AWS configuration |
| IAM | Defines execution roles and permissions in Terraform |

**Deployment note** — The local runner calls the handlers in sequence. The [Terraform rules](infra/terraform/eventbridge.tf) target classification and remediation separately for high and critical findings. Medium findings target notification directly. Verify handler inputs and the notification path for each severity before deploying. The local tests do not validate cloud routing.

For an infrastructure review, inspect the [variables](infra/terraform/variables.tf) and run the following from the project root with Terraform installed.

```bash
terraform -chdir=infra/terraform init
terraform -chdir=infra/terraform validate
terraform -chdir=infra/terraform plan
```

Use a sandbox account for any live testing. Review the plan and permissions before applying changes. Passing a first argument other than `--local` to `scripts/deploy.sh` starts an automatically approved Terraform deployment.

## Validation and testing

```bash
python3 -m unittest discover -s tests -v
```

The four tests cover EC2 isolation, SSH rule removal, S3 public access blocking, and the medium-severity notification path. Compare the console totals with the [generated state](console/data/incident-state.json) after a local run.

## Repository Structure

```text
├── assets/                          # Workflow GIFs and screenshots
├── console/                         # Local Security Incident Response Console UI + state JSON
├── docs/
│   ├── architecture.svg             # Animated 7-component architecture diagram banner
│   ├── demo.gif                     # Console & architecture explorer walkthrough GIF
│   ├── ARCHITECTURE.md
│   └── RUNBOOK.md
├── architecture.html                # Interactive architecture flow explorer (AWS & Local modes)
├── architecture.md                  # Companion component & severity routing docs
├── events/                          # Sample ASFF findings (GuardDuty, Config, S3, IAM)
├── infra/terraform/                 # Terraform IaC for Security Hub, EventBridge, Lambda, SNS, IAM
├── lambdas/
│   ├── classification/handler.py    # Finding classification & severity triage Lambda
│   ├── remediation/handler.py       # Containment actions and review decisions
│   ├── notification/handler.py      # Formatted SNS alert dispatcher Lambda
│   └── common/local_aws.py          # In-memory AWS control plane adapter for local runs/tests
├── scripts/
│   ├── simulate_incident.py         # End-to-end workflow runner & console state generator
│   ├── deploy.sh                    # Terraform / local deployment script
│   └── cleanup.sh                   # Resource cleanup script
└── tests/
    └── test_incident_response.py    # Unit tests for classification, remediation, and notification
```

## Documentation

- [Architecture Overview](docs/ARCHITECTURE.md)
- [Incident Response Runbook](docs/RUNBOOK.md)

## Cleanup

For a local run, stop the HTTP server. No AWS resources are created by the simulator. For a separate AWS deployment, verify the account and Terraform workspace and review `terraform -chdir=infra/terraform plan -destroy` before removing lab resources.

## License

This project uses the [MIT License](LICENSE).
