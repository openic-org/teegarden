# Contributing to Teegarden

Thank you for helping. Teegarden is licensed under the Apache License 2.0, and
contributions are accepted under the same license (inbound = outbound).

## Developer Certificate of Origin (DCO)

Every commit must be signed off, which certifies the Developer Certificate of
Origin (https://developercertificate.org): you wrote the change, or have the right
to submit it under the project's license.

Add the sign-off with `git commit -s`. It appends a line such as:

    Signed-off-by: Your Name <you@example.com>

The name and email must match the commit author. There is no separate agreement to sign.

## Licenses in this repository

| Content | License |
| --- | --- |
| Source code, domain packs | Apache-2.0 (LICENSE) |
| Example and reference designs (schematics, layouts) | Apache-2.0 (LICENSE) |
| Documentation and website text | CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/) |

The Teegarden name is covered by TRADEMARKS.md, not by these licenses.

## Third-party tools

Teegarden runs tools such as Xschem, ngspice and KLayout as separate programs.
Do not import GPL-licensed libraries (for example KLayout's Python module) into the
core package; keep them in a separate process or an optional plugin.
