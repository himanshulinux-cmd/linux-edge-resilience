# CSC 579 — Evaluating IoT/Edge Linux Distributions

This repository contains a static project website (`site/`), bi-weekly updates (`site/docs/`), progress logbook (`logbook/`), shell scripts (`scripts/`), and raw results (`results/`).

**Evidence boundary:** 
Debian 13 baseline benchmarking completed under the
1 GB RAM constraint. Two boot observations were
recorded: 24.007 s and 29.303 s.

Framework smoke tests passed, and SHA-256 verification
confirmed test-file integrity after a normal reboot.

Controlled abrupt-shutdown experiments and OpenWrt/
Alpine comparisons remain pending.

## Debian guest commands
```bash
cd ~/CSC579_Project_Ready
sh scripts/test_harness.sh
sh scripts/edge_probe.sh debian results/debian
sudo reboot
# After restart, from the same directory:
sh scripts/verify_persistence.sh results/debian
```
The smoke test uses temporary files and deliberately tampers with *a temporary test payload*, not user files.

## Vercel configuration
Connect repository to Vercel, set base directory to repository root, build command blank, and publish directory `site`.

## Publication
Report only measured results; do not describe a clean-reboot check as abrupt-shutdown resilience.
