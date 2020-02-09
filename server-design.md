# Data Server Design

This page describes the design of a new planned web interface/content server aiming to store and display recorded observations.

## Design assumptions

- more than one ground station (we want the project to grow)
- visually attractive (we want to get and retain more users)
- Flask (most of our scripts are in python, we want to be able to integrate them easily)

## Requirements

The MUST, SHOULD, MAY etc. keywords are used as specified in [RFC2119](https://tools.ietf.org/html/rfc2119).

- [ ] The ground station must be able to upload data automatically.
- [ ] Each ground station must have a profile with basic info (name, owner, operator, coords, hardware description, maybe photo)
- [ ] The ground station profile SHOULD be editable by its owner/operator.
- [ ] The ground station profile SHOULD allow managing configurations.
- [ ] Edited configuration MUST NOT affect earlier observations.
- [ ] A list of ground stations MUST be shown.
- [ ] A ground station profile MUST be shown in read-only mode (without and registration).
- [ ] The list of observations MUST be shown.
- [ ] The list of observations SHOULD be sortable.
- [ ] The list of observations SHOULD be paginated.
- [ ] The list of observations MAY be filtered.
- [ ] The server MUST be able to store observation artifacts
- [ ] The server MUST be able to store more than one artifact per observation (decoded image for now, but in the future also waterfall, radar plot, recorded audio and possibly more).

## Design

The framework to be used is Flask. <describe how we want to use flask>

The underlying database is PostgreSQL. The schema will be evolving over time (that's inevitable). There must be a mechanism to update it seamlessly. Fortunately, that's easy to do. We need a table with schema version. Each schema change is kept in a separate file. Each file starts with checking if the version is equal to n-1 and skips doing anything if it isn't. Each file upgrades the schema and the existing data in the DB. This way we can do continuous deployment.

There has to be a mechanism to automatically deploy updated version. Currently we control all pieces, but in the near future there will be at least one ground station that we'll not have direct access to. The software on it should upgrade itself automatically.

The code should have unit-tests.

The content repository should be organized in a way that allows more than one artifact per observation.

Access control. We need to have some form of user/ground station authentication.

## Tasks

- [ ] Database schema (+ viable way to update it)
- [ ] Deployment model (how to deploy new versions)

- [ ] Authorization
- [ ] Observation Upload Endpoint
- [ ] Simple panel for data management
- [ ] Observation listing/filtering/sorting
