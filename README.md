# ESPHome Web Exporter

[![CI](https://github.com/gitolicious/esphome-web-exporter/actions/workflows/ci.yml/badge.svg)](https://github.com/gitolicious/esphome-web-exporter/actions/workflows/ci.yml)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

A small ESPHome external component that adds a CSV export endpoint to the built-in web server.

## What it does

Enables a CSV download at `http://<esp-ip>/export/csv`. The file contains all public ESPHome entities with their current state.

The downloaded filename includes an ISO-8601 timestamp suffix (for example `esphome_export_2026-10-25T12-34-56.csv`) when the ESP has a synchronized clock. Otherwise it falls back to `esphome_export.csv`.

## Requirements

- An ESPHome device with an active `web_server`.
- A `web_server_base` with an explicit ID that is shared between `web_server` and this component.

## Installation

Add the component as an `external_component` in your ESPHome configuration:

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/gitolicious/esphome-web-exporter
      ref: main
    components: ["web_exporter"]
```

Then configure it together with your web server:

```yaml
web_server_base:
  id: ws_base

web_server:
  web_server_base_id: ws_base

web_exporter:
  id: web_exporter_id
  web_server_base_id: ws_base
```

See [`example.yaml`](example.yaml) for a complete minimal example.

## CSV format

The export uses `;` as the delimiter and contains the following columns:

| Column              | Description                                  |
| ------------------- | -------------------------------------------- |
| `type`              | Entity type (sensor, binary_sensor, ...)     |
| `name`              | Entity name                                  |
| `value`             | Current state                                |
| `unit_of_measurement` | Unit of measurement, if any                |
| `has_state`         | `true` if the entity currently has a state   |

## License

This project is released into the public domain under [CC0 1.0 Universal](LICENSE).

