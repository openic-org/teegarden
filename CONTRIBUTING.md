# Contributing to Teegarden

Thank you for helping. Each kind of content in Teegarden has its own license, listed
below. Contributions are accepted under the license of the content they belong to
(inbound = outbound).

## Developer Certificate of Origin (DCO)

Every commit must be signed off, which certifies the Developer Certificate of
Origin (https://developercertificate.org): you wrote the change, or have the right
to submit it under the license that applies to it.

Add the sign-off with `git commit -s`. It appends a line such as:

    Signed-off-by: Your Name <you@example.com>

The name and email must match the commit author. There is no separate agreement to sign.

## Licenses in this repository

| Content | License |
| --- | --- |
| Tool source code | AGPL-3.0-or-later (LICENSE) |
| Testbenches and checks | MPL-2.0 (LICENSES/MPL-2.0.txt) |
| Lessons (written design knowledge) | CC-BY-SA-4.0 (LICENSES/CC-BY-SA-4.0.txt) |
| Format specification | Apache-2.0 (LICENSES/Apache-2.0.txt) |
| Example and reference designs (schematics, layouts) | Apache-2.0 (LICENSES/Apache-2.0.txt) |
| Documentation and website text | CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/) |

Domain packs combine several of these: their testbenches and checks are MPL-2.0 and
their lessons are CC-BY-SA-4.0.

Mark each new file with its license, for example
`SPDX-License-Identifier: MPL-2.0`. For formats that cannot hold a comment, state the
license in a README in the same directory.

The Teegarden name is covered by TRADEMARKS.md, not by these licenses.

## Lessons and confidential information

Contribute the lesson, not the original circuit. Do not include confidential
schematics, foundry data or other material covered by an NDA, and check that your
employer's rules allow the contribution. You do not need to supply a circuit that
shows the problem; the project creates its own examples on open PDKs.

## Third-party tools

Teegarden runs tools such as Xschem, ngspice and KLayout as separate programs.
Libraries imported into the core package must have a license compatible with
AGPL-3.0-or-later. GPL-3.0 and GPL-2.0-or-later libraries are compatible;
GPL-2.0-only libraries are not and must stay in a separate process.
