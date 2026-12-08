# Homelab Journey

This github reposity will document my personal homelab project, focusing on self-hosting, automation of various services, media management, and secure remote access.

## Why do this?
  - I have seen many other people on social media create their own homelab project, inspiring me to do so. I've grown up around technology, and decided that a homelab project would allow me to gain skills that will be useful in the future, while being a useful tool for my everyday use.
  - This project is also an excellent opportunity to gain hands-on experience with infrastructure tools and grow my confidence in handling hardware and using Linux.

## Project Goals
  - Build a self-contained, reliable, and self-hosted environment
  - Learn Docker, Linux system controls and command line proficiency, Linux system administration, networking, and infrastructure documentation
  - Create an automated media pipeline and self-hosted photo management system
  - Establish and practice documentation habits

## Current Project Status
**Phase 1 - Core Foundation** (Current in-progress)

  - [ ] Hardware selected and purchased
  - [ ] Base OS and Docker + Portainer Installed
  - [ ] Tailscale remote access working
  - [ ] Dashboard (Homarr) and monitoring (Uptime Kuma) deployed

## Planned Infrastructure
  - Computer: Refurbished business miniature computers (Lenovo Thinkcenter, Dell Optiplex)
  - Network: Tailscale for security and easy remote access
  - Management: Docker + Portainer
  - Core Programs: Homarr, Uptime Kuma, Jellyfin + Sonarr + Radarr + Jellyseerr, Immich, Syncthing

### What does each program do?
  - Homarr - main dashboard
  - Uptime Kuma - monitors every program and sends out alerts if any issues are detected
  - Jellyfin - hub for shows, movies, and music
  - Sonarr - automated system for downloading and managing TV shows
  - Radarr - automated system for downloading and managing movies
  - Jellyseerr - visual interface for requesting movies and shows
  - Immich - manages and stores pictures and videos
  - Syncthing - syncs files across the system

## Documentation
  - [Hardware](docs/hardware.md)
  - [Services Overview](docs/services.md)
  - [Implementation Phases](docs/phases/)

## Roadmap
  - [ ] Phase 1: Core Foundation
  - [ ] Phase 2: Media automation pipeline
  - [ ] Phase 3: Photo management and File sync
  - [ ] Phase 4: Expansions
