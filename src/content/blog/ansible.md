---
title: "Configuration as code, Ansible joins the toolbox!"
description: "How I defined the entire infrastructure of my server in a private, dedicated repository, relying on Ansible for provisioning"
date: 2026-12-31
tags: [Ansible, Claude, Configuration as code, Cheaptrunk, Automation, Pull-based]
draft: false
---

Cheaptrunk.dev is made up of a set of n8n automations, Caddy and my website, and every configuration, script and adjustment was done by hand over several months, alternating trials, experiments and different approaches.

In this article I want to describe how I defined the entire infrastructure of my server in a private, dedicated repository, relying on Ansible for provisioning.

This choice lets me rebuild Cheaptrunk from scratch if needed, using only the repository and the backups of the n8n workflows. It also gives me a system that automatically corrects any drift, such as unintended changes, and frees me from having to apply updates by hand.

## Ok but, why Ansible? 

I chose Ansible mainly because it requires neither an agent nor an external server: installing Python on the VM is enough, and a configuration organised in YAML playbooks stays readable and tidy. I ruled out tools such as Puppet or Chef because they seemed better suited to more complex architectures. I also ruled out managing everything with Bash scripts, as that would have taken a lot of time and energy and produced rougher, less reliable results.

## The pull-based model strikes back

My first question was how to get the configuration onto the VM. Ansible can work in push mode, where my computer, or a pipeline, connects to the VM over SSH and applies the playbook, or in pull mode, where the VM downloads the repository by itself and applies it to itself. On my server, SSH access is open only from my own addresses and I wanted to keep it that way: pushing from GitHub Actions would have forced me to open access to GitHub's addresses and to leave in the pipeline a key able to log in as root. So I chose pull mode, with ansible-pull launched periodically by a systemd timer, the same pull-based deployment mechanism I already use to publish the website.

With this setup, if the VM is the one downloading the configuration, how does it know it can trust it? The most common approach is to trust the branch, that is, to apply whatever commit sits at the top of a branch of a dedicated repository. It is a simple and very widespread solution, but in practice it hands root access on your server to anyone who manages to write to that branch: whoever gets hold of the GitHub account, a pipeline token, a compromised third-party action or a bot. Permissions could be reduced and actions pinned by hash, but these measures only make a compromise less likely.

So I decided to go in a somewhat different direction and move the trust onto the VM itself, by having it verify a signature. The repository dedicated to the Cheaptrunk infrastructure has two branches: main, where changes arrive, including those made through the web interface and, in the future, by automated tools such as Renovate or Dependabot, and production, the only branch the VM actually reads.

Production only moves forward through a merge signed on my computer, with an SSH key dedicated exclusively to signing and clearly different from the one I use to connect to the VM. On the VM, ansible-pull runs with the verify-commit option and applies the commit only if the signature matches a key listed in the allowed_signers file, which is itself managed by the repository. Checking the latest commit is enough, because the signed merge contains the identifier of everything underneath it: the signature covers the entire content of the repository at that point.

![Diagram titled "Only a merge signed by me reaches the VM", in three columns: My computer, GitHub, The VM. On my computer, changes are committed and pushed to main, an untrusted branch that also receives web edits, pull requests and bots; promote.sh, where I read the diff and sign, merges main into production, highlighted in blue as the branch that accepts signed merges only. On the VM, infra-sync checks that the commit only moves forward and that its signature is valid; if both checks pass, ansible-pull applies the playbook, otherwise no tasks run and an alert is sent.](/images/blog/ansible/trust-model.svg)

A signature alone is not enough, though, because an old signed commit stays valid forever, and anyone able to write to production could roll the VM back to a past configuration. On GitHub this problem is solved with a ruleset that forbids force pushes, but rulesets are not available for private repositories on the free plan, and in any case a compromised administrator account could disable them. So I moved this check onto the VM as well: a small script called infra-sync remembers the last applied commit, accepts only commits that descend from it and then passes to ansible-pull the exact identifier it has checked. As a result, the credentials that can become root on the server are still just two, the SSH key and the signing key, and both are stored locally. Someone who compromised GitHub could certainly do damage, for example by blocking releases, but could not run code directly on the VM or gain root privileges on it.

## My journey with Ansible 

To reach a configuration like this I worked in stages, first building everything in push mode from my computer, with the SSH session open, and turning on the automation only at the end. I copied the files from the VM into the roles as they were and ran the playbook in check mode until it no longer showed any difference between what was actually installed and what was defined in YAML:

```bash
ansible-playbook -i inventory/push.yml site.yml --check --diff --ask-vault-pass
```

Only after completing this phase did I introduce further changes, such as tighter permissions on the WireGuard configuration, the removal of a Caddy installed via apt that was no longer needed, and Docker images pinned by version and digest. Secrets are encrypted with Ansible Vault and never passed in plain text through my computer: I generated the templates directly on the VM and passed the values to ansible-vault through a pipe. On the VM, Ansible runs in a dedicated virtualenv, with dependencies locked by version and by hash, and reads the repository with a read-only deploy key.

## The tests...

Before letting the VM update itself, I wanted to test a set of edge cases, so I prepared three test branches: one with an unsigned commit (checking that a signature is required), one with a commit signed by an unknown key (checking that the signature is the right one), and one that went back to an old but properly signed merge (checking the history and the ancestry of commits). All three were rejected, each by the intended check, while a regular commit was applied.

## ...the monitoring... 

To monitor the state of the VM and the website I rely on two free external services. The first is Healthchecks.io, which receives a signal every time the infra-sync script completes a successful run and a different one every time it fails, and notifies me if it receives nothing for 45 minutes. The second is Hyperping, which checks that the website and the subtitle translation form are online.

## ...and the updates!

For operating system updates I chose to rely on unattended-upgrades, the Ubuntu tool that installs updates automatically, and configured it so that every night it applies not only security patches but also regular fixes and Docker updates. This choice knowingly gives up exact reproducibility: by looking at the repository I cannot tell which package versions are installed on the VM on a given day, because they change from night to night. In return, I can be certain that security fixes are applied a few hours after they are published, without depending on me. At a time when progress in AI is making both the discovery and the exploitation of vulnerabilities ever faster, this seems to me one of the priorities. In any case, the repository was never meant to pin the versions of system packages: the only pinned versions are those of the Docker images, referenced by their digest, and that of Ansible with its dependencies.

I could have achieved a similar result by adding a simple apt upgrade to the playbook, but I would have lost a property I care about: idempotence. A playbook is idempotent when, run on a server that is already configured, it changes nothing. In my case this means that every Ansible run on an aligned VM ends without changes, and that when it does report a change, it is either one of my commits or a manual change that needs correcting. With package updates inside the playbook, almost every run would report changes, and telling apart the ones that matter would become much harder. Instead, Ansible only manages the configuration of unattended-upgrades, which is a file like any other and stays stable over time.

This is therefore a deliberate trade-off, which besides immediate patches brings everything unattended-upgrades already knows how to do. Updates happen at a fixed time, at two in the morning (UTC). The reboot happens only when an update requires it, and always at three. Kernels that are no longer used are removed, while the previous one is kept as a fallback. Packages that would need manual intervention, for example because I changed their configuration, are set aside instead of being installed blindly.

![Timeline titled "At night the VM updates and reboots by itself", a typical night in UTC from 01:30 to 05:00. infra-sync runs every 15 minutes across the whole night; system updates run between 02:00 and 02:15; the reboot, only if required, is highlighted in blue at 03:00 with a dashed line; the first infra-sync after boot runs at 03:05; the full infra-sync run takes place between 04:00 and 04:30.](/images/blog/ansible/night-schedule.svg)

This system obviously does not cover everything and is not perfect: if my computer were compromised, whoever controls it would have both the signing key and SSH access to the VM. Also, the signature certifies that I approved a change, not that the change is correct: that is why the script I use for releases always shows me the full diff before asking for confirmation. Docker images and system packages also come from outside and are not covered by the signature, a limitation that pinned versions reduce without removing it.

## What will come next!

The next step will be to manage image updates with Renovate or Dependabot, which will open pull requests on the main branch of the Cheaptrunk infrastructure repository. The two-branch model was designed with this in mind as well: those changes will reach the VM only after going through my diff and my signature.

I designed and carried out this work with the help of Claude, which I used to discuss the choices, write the roadmap of stages and check commands and configurations. I ran and verified every command and script on the VM myself.
