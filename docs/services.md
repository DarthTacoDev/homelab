# Services

This file should provide clarification on each program, their role, and how each work together

## Planned Implementation of Programs
  - Jellyfin
  - Jellyseerr
  - Radarr
  - Sonarr
  - Homarr
  - Immich
  - Uptime Kuma
  - Syncthing

## Media Pipeline Overview
**Goal**: Create a system that automatically downloads requested media and allows easy access 

1. **Prepare storage**
	
	- Create folders on server (optionally second drive)
		- `/data/media/movies`, `/data/media/tv`, `/data/torrent`, `/data/media/music`
	
2. **Deploy core media apps**
	
	- Use Portainer stacks or individual containers
	- Jellyseerr: Handles requests from the front-end
	- Sonarr: Grabs requested TV shows
	- Radarr: Grabs requested Movies
	- Jellyfin: Acts as a media player and server
	- Download client: qBittorrent for easy of use and safety
	
3. **Connect**
	
	- Point Sonarr and Radarr at the download client
	- Point Jellyseerr at Sonarr + Radarr
	- Point Jellyfin at the media folders
	- Configure quality profiles and root folders carefully
	
4. **Test the full flow**
	
	- Request a movie/show in Jellyseerr
	- Watch it get sent to Radarr/Sonarr, downloaded and moved to correct folder, where it should then appear in Jellyfin and play without issue
	- Play on phone, TV, or other devices
	
5. **Finishing touches and polishes**
	
	- Add the new services to Homarr and Uptime Kuma
	- Set up basic authentication or rely on Tailscale for access controls at first
	- Optional: add overseerr-style notifications or discord/telegram alerts

## Photos and File Sync Overview
**Goal**: Self-hosted Google Photos alternative and easy file syncing between devices

1. **Deploy Immich**
    
    - Create a dedicated folder or use a separate drive for the photo library
    - Follow the official Immich Docker install
      - [Immich Docker Documentation](https://docs.immich.app/install/docker-compose/)
    - Create account and start uploading a test album from phone
    
2. **Mobile setup**
    
    - Install the Immich app on phone
    - Enable background backup for Camera Roll
    
3. **Add Syncthing**
    
    - Deploy Syncthing
    - Sync important folders (documents, projects, etc.) between laptop, phone, and the server

4. **Update dashboard & monitoring**
    
    - Add Immich and Syncthing to Homarr and Uptime Kuma
    
