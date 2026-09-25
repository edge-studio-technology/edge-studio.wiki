# Things you can test

A checklist for beta testers. New to Edge Studio? Start with [Getting Started](Getting-Started).

You do not need to test every item below. These are suggested areas where feedback is useful.

## Installation

* Does the one-line install command complete without errors?
* Can you open Edge Studio at `https://<pi-ip>:8080`?
* Does the self-signed certificate warning behave as expected?
* Does the first-run setup wizard load correctly?
* Can you create a local admin PIN or password and sign in?
* After a reboot, does Edge Studio start automatically?

## Minima

* Does the Minima node start automatically?
* Does it begin syncing without manual steps?
* Is the Minima status page understandable?
* Are wallet, token, peer, backup, restore, and node status screens clear?
* Do you see errors, stalled sync, or unclear messages?

## Integritas

* Can you connect or activate Integritas successfully?
* Can you stamp a file or data payload?
* Are the proof UID, hash, and on-chain status shown clearly?
* If a proof is pending or fails, is the status understandable?

## Devices

* Can you add the devices, sensors, sources, or targets you have available?
* Are setup guides clear enough for wiring, configuration, or connection?
* Do manual test actions work, such as read, pulse, capture, publish, or webhook receive?
* Are validation errors clear when settings are wrong?
* Are we missing support for any device, sensor, camera, protocol, or data source you want?

## Workflows

* Can you create a workflow using your devices and data sources?
* Can you trigger workflows manually, on a schedule, by webhook, MQTT, GPIO, or other events?
* Do workflow blocks run as expected?
* Does Show preview display the expected data?
* Does Stamp data create an Integritas proof where expected?
* Are workflow errors clear?
* Are there missing actions, triggers, conditions, or output blocks?

## Diagnostics and logs

* Are workflow runs, device reads, Integritas proofs, and errors saved correctly?
* Do logs contain enough information to understand what happened?
* Are timestamps, statuses, payload previews, and error messages clear?
* Would filtering, searching, sorting, or export options help?
* Are there too many logs, too little detail, or anything confusing?

## General usability

* Is the navigation clear?
* Are page names, button labels, and error messages understandable?
* Did anything feel slow, broken, or confusing?
* Were there steps where you were unsure what to do next?
* What feature would make this more useful for your real setup?