# PA Radar BW6

## Overview

This component represents the PA Radar integration built in BW6.

## Responsibilities

- Poll PA API
- Download images
- Generate article XML
- Zip and archive output
- Send to Cuedam

## Flow Overview

1. PAPoller receives items
2. PARadar processes single item
3. Files written to temp
4. Zip created
5. Archive
6. Cleanup