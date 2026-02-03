# MEMORY.md

## HubSpot Integration
- **Portal ID:** 21763162
- **Token Location:** `/root/.hubspot/.env`
- **Token File Permissions:** 600 (root only)
- **Created:** 2026-01-31

To use: `source /root/.hubspot/.env` then reference `$HUBSPOT_API_KEY`

## Contacts Overview
- **Total Contacts:** 23,607
- **Sources:** Mostly bulk import (OFFLINE/IMPORT), 37 recent via INTEGRATION (likely Instagram app)
- **Duplicates:** ~2-5% estimated (primarily phone number duplicates)

## Security Notes
- Token has full CRM access
- Rotate at: https://app.hubspot.com/private-apps/21763162
- Update `/root/.hubspot/.env` after rotation

## Notion Workspace
- **Claw Projects Page:** https://notion.so/2fbac55b-e087-8126-96a7-e9cff9f44930
- **Token:** `/root/.notion/credentials`
- **Projects Tracked:**
  - Instagram ↔ HubSpot Integration
  - ComfyUI Image Generation
  - N8N Workflow Automation
