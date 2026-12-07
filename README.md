# Headless Linux GPU Server & Zero-Trust Hybrid AWS Lab

A self-hosted headless Debian 13 compute/AI server paired with network-wide DNS filtering and a zero-trust Tailscale (WireGuard) mesh extending into an AWS VPC.

## Architecture & Hardware
- **Headless Compute / AI Server (`debian1`):** Debian 13 Linux equipped with an **NVIDIA RTX 3060 Ti (8GB VRAM)** running containerized GPU workloads (`auto_clipper.py`, FFmpeg NVENC, OpenCV) and local AI/compute services.
- **Network-Wide DNS (AdGuard Home):** Local DNS filtering, custom rewrites, and query logging across LAN devices.
- **Zero-Trust Hybrid Mesh (Tailscale / WireGuard):** Connects workstations, `debian1`, and a zero-inbound-port AWS EC2 VPC subnet router (`172.31.0.0/16`) with zero public SSH ports exposed.

## Key Operations & Skills Demonstrated
- **Headless Linux Administration:** Debian 13 server hardening, `systemd` service management, NVIDIA driver/CUDA maintenance, storage management, and unattended OS patching.
- **Containerized GPU Workloads:** Docker deployment with NVIDIA Container Toolkit for hardware-accelerated video/AI pipelines.
- **Networking & Zero-Trust Security:** WireGuard overlay routing (Tailscale), SSH key/Tailscale SSH authentication, AdGuard Home DNS sinkholing, and private hybrid cloud connectivity.

## Related Repositories
- [aws-tailscale-zero-trust-vpc](https://github.com/erick-atrisco/aws-tailscale-zero-trust-vpc) — Automated AWS EC2 VPC subnet router with zero inbound Security Group rules.
