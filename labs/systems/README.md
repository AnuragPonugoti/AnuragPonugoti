# Systems administration lab

**Status: Planned; not yet executed.**

## Goal
Build an isolated Windows Server evaluation VM and Windows client, plus an Ubuntu VM. Use an internal virtual network and snapshots.

## Tasks
- Configure static server addressing and DNS.
- Install AD DS and create a test domain (lab.example).
- Join the client; create fictional users and security groups.
- Configure a test shared folder and verify least-privilege access.
- On Ubuntu, create a non-root user and inspect permissions with id, ls -l and stat.
- Document rollback and restore from snapshot.

## Validation
Record domain join, DNS resolution, permitted and denied file access, and Linux permission checks. All observed results are pending. Never use workplace credentials or expose lab services to the internet.
