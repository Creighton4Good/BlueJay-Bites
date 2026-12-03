# Spike: Accessing the staging database without inbound IP rules

Issue: #289, "[Spike] Create AWS Systems Manager or way to not need inbound rules to access AWS DB"

Status: **In progress.** Option C was tested on 2026-12-03 and does not work for RDS. Option A is the recommended next step.

---

## Problem

The staging database (RDS instance `bjbites-staging`, database `bluejaybites`, region us-east-2) is reachable only from IPv4 addresses listed in the security group `bjbites-staging-db`. See [aws-staging.md](aws-staging.md#rds--the-database).

To connect from MySQL Workbench or the local backend, each team member has to:

1. Find their current public IPv4 address.
2. Add an inbound rule for MySQL/3306 from that address with `/32`.
3. Do it again whenever their IP changes, for example on a different network, on campus vs. home, or after a router restart.

This was raised as a blocker in the 11/13 meeting. It also has downsides beyond the hassle:

- The rule list grows over time and nobody knows which entries are still in use.
- The database has to be reachable from the internet for this to work at all.
- Onboarding a new member needs someone with EC2 permissions to edit the security group.

### Current state (checked 2026-12-03)

- The RDS instance is **publicly accessible**. Its endpoint resolves to a public IP.
- The security group `bjbites-staging-db` has about 15 per-person inbound rules. Many of them are Creighton campus addresses (`147.134.x.x`), which change often.
- One rule is IPv6, which doesn't work with this IPv4 endpoint, and one looks like a typo (`.0/32`).
- The backend reaches the database through a security-group rule, not an IP rule. Options A and C would use the same pattern.
- Single AZ (`us-east-2b`), no Multi-AZ.

To connect from MySQL Workbench or the local backend, each team member has to:

1. Find their current public IPv4 address.
2. Add an inbound rule for MySQL/3306 from that address with `/32`.
3. Do it again whenever their IP changes, for example on a different network, on campus vs. home, or after a router restart.

This was raised as a blocker in the 11/13 meeting. It also has downsides beyond the hassle:

- The rule list grows over time and nobody knows which entries are still in use.
- The database has to be reachable from the internet for this to work at all.
- Onboarding a new member needs someone with EC2 permissions to edit the security group.

## Goal

Team members can connect to the staging database from any network:

- without editing security group rules,
- using their existing AWS IAM login (`aws login`),
- and ideally with the database no longer open to the public internet.

---

## Options

### A. Session Manager port forwarding through a small EC2 instance

Run a tiny EC2 instance in the same VPC as RDS. It has the SSM agent and no inbound rules at all. Developers open a tunnel through Session Manager.

Then connect MySQL Workbench or the backend to `127.0.0.1:3306`.

**Pros:** This is the standard, well-documented approach. It needs no inbound rules, and access is controlled by IAM.
**Cons:** It adds a resource to maintain and patch, plus a small monthly cost.
**Cost (estimate, not verified):** about $3/month for the instance, plus about $3.60/month for a public IPv4 address. VPC endpoints instead of a public IP cost more, roughly $7/month each.

### B. Session Manager port forwarding through the running ECS task (ECS Exec)

Use the existing Fargate task for `bjbites-backend` as the tunnel host instead of a separate EC2 instance. Session Manager supports port forwarding to a remote host through an ECS task when ECS Exec is enabled.

**Pros:** No new resources and no extra cost.
**Cons:**
- The target ID changes on every deploy or restart. A small helper script would have to look it up.
- It ties DB access to the backend container. If the backend is down, there is no DB access.
- It gives developers shell access into the production-like container.

### C. EC2 Instance Connect Endpoint

An EC2 Instance Connect Endpoint (EIC Endpoint) in the VPC can open a TCP tunnel to a private IP.

**Pros:** The endpoint itself has no hourly charge, and there is no instance to maintain.
**Cons / to verify:**
- Confirm that remote port 3306 to an RDS private IP is allowed. AWS has published a walkthrough for RDS, but this needs testing in our account.
- The RDS private IP can change, for example after maintenance or failover.
- Sessions are limited to about 1 hour.

**Test result (2026-12-03): does not work for RDS.**
I created an endpoint in the RDS subnet, allowed 3306 from its security group on `bjbites-staging-db`, and opened a tunnel with `aws ec2-instance-connect open-tunnel`. The tunnel opens, but connecting is rejected with:

> The specified RemotePort is not valid. Specify either 22 or 3389

EIC endpoints only allow ports 22 (SSH) and 3389 (RDP), so they cannot reach MySQL on 3306 directly. Using EIC would require SSHing into an EC2 instance and forwarding from there, which needs an instance anyway, the same as option A.
---

## Recommendation

1. ~~Test option C first.~~ Tested. It does not support port 3306 (see above).
2. **Use option A.** Every working option needs a small EC2 instance in the VPC, and SSM port forwarding is the simplest way to use one.
3. Avoid B for routine use. It is fine as a one-off emergency path.