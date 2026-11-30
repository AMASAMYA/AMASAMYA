# Release history

This file lists the main changes to the Chrome and Edge extension since version 4.3.1. It replaces the old roadmap, which stopped at version 4.3.1. It does not list future plans.

The current version is **5.5.2**. To read about its limits, see the [README](../README.md#limits).

## 5.5.2

- Pages are checked more efficiently because style information is reused.
- If one audit engine has five or more information-only results, they are grouped together.

Version 5.5.1 was not released separately for Chrome or Edge.

## 5.5.0

- Added panel keyboard shortcuts for moving between failures, hearing the summary, and filtering findings.

## 5.4.3

- Links now use the web platform's new address, `platform.amasamya.com`.

## 5.4.1

- Three or more matching findings are grouped together.
- Changed the focus indicator check in Interaction Sweep. Its results are still unreliable. See the limits in the README.
- Made the Site Crawl text easier to understand.

## 5.4.0

- Added Interaction Sweep, which checks focus, simulated key presses, and controls that only work with a mouse.

## 5.3.5

- The panel now shows the correct version.
- Keyboard focus moves to the panel when it opens in Edge.

## 5.3.4

- Removed a link to the AMASAMYA Academy, which has closed.

## 5.3.2

- Findings name the affected element without needing to be expanded.
- Added a report that can be saved as an accessible PDF.
- Includes the screen reader fixes prepared for version 5.3.1.

## 5.3.0

- Added a VPAT export. It shows how its six criteria relate to GIGW 3.0 and IS 17802. There are no separate checks for these standards.
- Added visual comparisons to Audit History.

## 5.2.0

- Added scheduled crawls, with optional alerts to Slack, Microsoft Teams, or another webhook.
