# Engineering Plan (tentative)

## Milestone 1 - April
* Basic skeleton of each components
* Deal preparation worker and API
* Retrieval module

## Milestone 2 - May
* Replication Module
* Deal Tracking Module

**Dependency**
* Boost client CLI - ETA 2022 April

## Milestone 3 - July
* Bidbot integration

**Dependency**

bidbot/powergate new API - ETA 2022 Q2

## Milestone 4 - August
* Web UI

## Unknowns
The client can use the software to 
* Select storage providers based on their ranking
* Define replication strategy based on ranking
### Dependency
* Panko integration with filrep/estuary
### Open questions
* Provide data to Panko - needs manual process to onboard each new providers and an authority to verify provider identity
* Eliminate lotus dependency?
* Deal tracking - use lotus or glif blob data
* Ranking - let client to filter and choose miner rather than implementing a built-in algorithm