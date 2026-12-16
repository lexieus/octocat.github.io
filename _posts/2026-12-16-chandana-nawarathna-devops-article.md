layout: post
title: "Linux auditd: System-Level Auditing for DevOps Security"
date: 2026-12-16 09:00:00 +0530
author: Chandana Nawarathna
categories: [DevOps]
tags: [linux, security, auditd, devops, monitoring]
description: "A practical guide to enabling and using Linux auditd for system‑level audit logging, rule creation, and forensic analysis."
---

# Linux auditd: System‑Level Auditing for DevOps Security

## Why auditd matters for DevOps

Modern infrastructure is a layered stack — kernels, containers, orchestrators, and cloud services. When a security incident occurs, knowing *what* happened, *when*, and *who* triggered it is essential for containment and forensic analysis. Linux `auditd` provides kernel‑level auditing that records syscalls, file accesses, privilege escalations, and more. Unlike application‑level logging, auditd captures events at the operating system level, making it invaluable for:

- Detecting unauthorized access or configuration changes
- Meeting compliance requirements (PCI‑DSS, HIPAA, SOC 2)
- Investigating container breakout or privilege‑escalation attempts
- Correlating events across multiple hosts in a cluster

This article walks through enabling auditd, creating practical audit rules, and querying the resulting logs — all with safe, non‑destructive examples you can adopt in development or staging environments.

## Installing and starting auditd

On Debian/Ubuntu‑based systems, auditd is not installed by default. The following commands set it up and start the service. These are read‑only setup steps; they do not modify runtime state beyond adding the package and enabling the daemon.

```bash
# Install the audit daemon and a simple UI for viewing logs
sudo apt update
sudo apt install -y auditd auditui

# Enable and start the service (requires reboot or systemctl in your env)
sudo systemctl enable auditd --now
```

On Red Hat/CentOS/Fedora the package is `audit` and the service name is the same. On Alpine the `audit` package may be available through the community repository.

> **Note** – The examples below assume auditd is running. If you are on a minimal container without the kernel module loaded, some syscalls may not be recorded, which is expected in sandboxed environments.

## Understanding the default rule set

When auditd starts with no custom rules, it still records a baseline set of events based on the kernel’s default profile. You can view the active rules with:

```bash
auditctl -l
```

Typical output includes rules for watching the system log, the kernel keyring, and other core objects. The `-l` flag lists all currently loaded audit rules in a human‑readable format.

If the output is empty, auditd is running but no extra watches are active — which is fine for a starter setup. You can add targeted rules as shown next.

## Creating custom audit rules

The core tool for adding rules is `auditctl`. Rules follow the pattern:

```
auditctl -w <path> -p <permissions> -k <key>
```

- `-w` watch a file or directory
- `-p` specify permissions: `r` (read), `w` (write), `x` (execute), `a` (attribute change)
- `-k` assign a free‑form key string that will appear in log entries, making later search easy

### Example 1: Watch /etc/shadow for any write or attribute change

```bash
sudo auditctl -w /etc/shadow -p wa -k shadow‑watch
```

This records any write (`w`) or attribute change (`a`) to `/etc/shadow`, tagged with the key `shadow‑watch`. The key is what you’ll query later.

### Example 2: Monitor execution of chmod on /opt/app

```bash
sudo auditctl -a exit,always -F arch=b64 -F euid=0 -F auid >= 1000 -F auid <= 65535 -S chmod -F dir=/opt/app -k chmod‑opt‑app
```

This more complex rule watches for `chmod` syscalls executed by processes with a UID in the normal user range (1000‑65535) when the target directory is `/opt/app`. The `-a exit,always` directive means log the event on syscall exit, and `-F arch=b64` filters for 64‑bit architectures.

> **Safety tip** – When experimenting, use a test directory or a file you can revert changes on. The rules are additive; you can remove them later with `auditctl -d <path>` or `auditctl -r <rule-number>`.

## Querying and analyzing audit logs

Auditd writes records to `/var/log/audit/audit.log`. Each line is a JSON‑ish record containing fields such as `type`, `msg`, `auid`, `uid`, `pid`, `sid`, and the syscall name. The following utilities make searching feasible.

### Searching by key

```bash
ausearch -k shadow‑watch
```

This prints every audit record that carries the key `shadow‑watch`. Useful after you’ve watched a sensitive file.

### Viewing recent events

```bash
ausearch -ts recent
```

Shows the most recent entries from the audit log. The `-ts` flag interprets timestamps; `recent` defaults to the last few minutes, but you can specify a range (`-ts today`, `-ts yesterday`, etc.).

### Generating summary reports

```bash
aureport -w
```

Generates a summary of all watched‑file events, including count, success/failure, and the associated keys. This is handy for quick overviews on staging boxes.

### Using auread for human‑readable output

```bash
auread -i /var/log/audit/audit.log | head -n 20
```

Prints the first 20 log entries in a more readable format, showing the syscall, arguments, and outcome.

## Integrating auditd into CI/CD pipelines

In a CI/CD context, you might want to capture audit events during test runs without impacting production. A common pattern:

1. **Enable auditd on the build agent** with a minimal rule set (e.g., watch the workspace directory for unexpected writes).
2. **Collect logs** as an artifact of the job.
3. **Post‑process** with `aureport` or `ausearch` to flag anomalies.

Because auditd operates in the kernel, the overhead is modest, but on heavily provisioned agents you may want to limit rules to the specific paths your build touches.

```bash
# Example: minimal rule for a CI workspace
sudo auditctl -w /tmp/ci-workspace -p wa -k ci‑workspace‑watch
```

After the job finishes, you can retrieve the log:

```bash
cat /var/log/audit/audit.log | gzip > ci-audit-log.gz
```

Then archive or ship to your centralized logging system.

## Best practices and operational tips

| Practice | Recommendation |
|----------|----------------|
| **Start minimal** | Enable auditd and verify baseline logging before adding rules. |
| **Use keys liberally** | Assign a unique key to each rule; it makes `ausearch -k <key>` the primary navigation method. |
| **Scope to real paths** | Only watch paths that are critical and change rarely (e.g., `/etc/shadow`, `/etc/sudoers`, application config dirs). |
| **Review logs periodically** | `aureport -w` and `ausearch -k <key>` on a regular cadence to catch drift. |
| **Combine with other layers** | Auditd complements Kubernetes audit logging, NetworkPolicy logging, and cloud‑provider CloudTrail/Audit logs. |
| **Preserve log integrity** | Ship auditd logs to a tamper‑evident destination (e.g., write‑once storage, S3 with Object Lock, or a SIEM). |
| **Test in staging first** | Deploy rules on a dev or staging node, generate some expected activity, and confirm the logs contain the entries you expect before rolling out. |

## Conclusion

Linux `auditd` gives DevOps teams a kernel‑level window into what processes, users, and scripts are doing on your systems. By installing auditd, adding a few well‑scoped rules, and learning to query the logs with `ausearch` and `aureport`, you can detect configuration drift, investigate security incidents, and satisfy compliance audits — all without modifying application code.

Start small: install auditd, watch one critical file, and query its logs. Iterate from there, adding rules as your threat model or regulatory requirements evolve. When combined with application‑level logging, container runtime metrics, and cloud‑provider logs, auditd becomes a cornerstone of a defense‑in‑depth observability strategy.

*Always test audit rule changes in a non‑critical environment first. The examples above use safe, read‑only patterns; avoid adding persistent watches on production paths without verifying the impact and having a rollback plan.*