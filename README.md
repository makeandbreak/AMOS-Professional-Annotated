# AMOS Professional Annotated

This repository shares selected annotated AMOS Professional source and
supporting analysis with the community. The source is based on the
[AMOS Professional Official repository](https://github.com/AOZ-Studio/AMOS-Professional-Official),
as available in 2026.

The work focused on AMOSPro logic and declarations that benefited from
explanation, rather than attempting to annotate every file or instruction.
Retained files may still contain unannotated sections. The source files use the
`.s.txt` suffix; annotations and translations may prevent them from assembling.
Treat them and the associated documentation as reference material, not as a
buildable source tree.

## What is here

- [src annotated](src%20annotated/): selected annotated assembly.
- [Docs](Docs/): source and build analysis, including a cumulative
  [source overview](Docs/Source%20analysis/summary_overview_2026-12-26_1336.md)
  and provisional product history.
- [Snippets](Snippets/): focused explanations of individual subsystems.

The annotations and documentation were created through a human-led,
block-by-block workflow with assistance from GitHub Copilot (nicknamed Byte)
in Visual Studio Code. AI-assisted analysis can be wrong or incomplete:
check the original source and test behavior before relying on a finding.
Comments identifying possible issues have been retained, but do not by
themselves establish confirmed defects or fixes.

## Licensing and provenance

The original AMOS source distribution provides an MIT
[license](LICENSE). Its terms require the copyright and permission notice
to accompany copies or substantial portions of the covered software.
François Lionet's upstream README also requests a boot-screen copyright
notice for derived applications; that request is distinct from the text of
the MIT license.

The PowerPacker headers were annotated during the analysis but are not
included here: they carry separate 1990 Nico François copyright and
"All Rights Reserved" notices, and redistribution permission has not been
verified. The AMOS root license does not establish permission to reuse them.
Check other third-party material individually as well.

## Building and installation

This repository is for reading and analysis. To build AMOS Professional, use
the original source and the appropriate toolchain; the following videos
document my experience:

- [Install AMOSPro on Amiga](https://youtu.be/YNZ3eqVNU9M)
- [Build on Amiga](https://youtu.be/NeZGQh0zv8c)
- [Build on Windows](https://youtu.be/LOhXxYsfggQ)

## AMOS present and future

AMOS Professional is based on the original 68000 source code by François
Lionet. Thank you!

I obtained the AMOS sources in 2024 and wanted to learn their internals and
explore a Rust implementation on Windows. The source was difficult for me to
understand using conventional methods alone. AI assistance later made a
human-led, block-by-block analysis practical; the token cost for this work
in 2026 was about 100 USD.

I hope this material helps others learn about AMOS and supports future
AI-assisted work. It is a stepping stone, not a finished port.
