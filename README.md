# src-marimo-whisperx

Setup voor Marimo op SURF Research Cloud (SRC).

## Inhoud
- `playbooks/` — Ansible-playbooks die op de SRC-workspace zelf draaien (`hosts: localhost`) en Marimo installeren, bereikbaar via de SRC-Nginx.
  - `marimo_v7.yml` — actuele versie (Marimo via uv, ResearchDrive-symlink).
  - `whisperx_v1.yml` — variant met WhisperX/CUDA.
  - Overige `marimo_v*.yml` — eerdere versies.

## Gebruik in SRC
Voeg het playbook toe als Ansible-component in SRC met de HTTPS-URL van deze (private) repo en een read-only token als "Script source credentials".

## Later
- vLLM voor het genereren van synthetische data (apart script/playbook).
