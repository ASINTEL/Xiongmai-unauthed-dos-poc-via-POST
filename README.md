## Overview

This proof of concept (PoC) was originally developed to investigate an unauthenticated Pan-Tilt-Zoom (PTZ) movement vulnerability. During testing, the scope expanded to examine how the device processes unauthenticated PTZ commands and their potential impact on service availability.

## What the PoC Does

`ptz.py` performs four sequential steps:

1. **Baseline assessment** — Sends an initial HTTP request to establish device availability and record the response body size.
2. **Vulnerability trigger** — Submits an unauthenticated PTZ command to exercise the relevant command-dispatch branch.
3. **Response analysis** — Captures the HTTP response status and identifies whether the server returns a `404 Not Found`.
4. **Post-trigger assessment** — Waits 10 seconds before repeating the initial request and classifying the device's availability.

## Technical Details

The vulnerability investigation centers on the device's HTTP command-dispatch mechanism. Rather than relying exclusively on conventional URL routing, the dispatcher searches the incoming HTTP request for a command identifier using `strstr()`.

Consequently, an HTTP `404` response alone is insufficient to determine whether the underlying command was processed.

The PoC therefore evaluates both the immediate HTTP response and subsequent device availability to better characterize the impact of the vulnerability.

## Disclaimer

This proof of concept is intended for security research, vulnerability validation, and authorized testing only. Testing may disrupt normal device operation.
