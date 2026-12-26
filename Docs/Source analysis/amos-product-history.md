# AMOS product history and compatibility context

**Research date:** 2026-12-13  
**Status:** Preliminary, not a complete release inventory. This standalone
summary can be expanded as new evidence is checked.

The original AMOS product, its compiler, Easy AMOS, AMOS Professional and
the Professional Compiler are related but distinct products. STOS on the
Atari ST preceded AMOS. A product version, a component version, a source-file
signature and an AmigaOS version are not interchangeable.

## Date and evidence conventions

Dates below are reported launch dates, dates attached to contemporary
documents, or explicitly marked estimates. A dated updater document shows that
the version existed by that date; it does not by itself establish the day on
which it became available. Dates inferred from release order are approximate.
An archive's upload or file timestamp is not taken as the original release
date. Unknown means this research has not established a defensible estimate.

Primary evidence includes the AMOS Professional manual's historical summary
and contemporary AMOS updater documents. Secondary catalogs identify some
additional versions but do not necessarily establish their release status.
Links are references to sources, not permission to republish their contents.

## Original AMOS BASIC / The Creator

| Version | Reported or estimated date | Short description and evidence |
|---|---|---|
| 1.0 | 1990? | A secondary catalog lists an early developed version; public release status is unknown. The author's history identifies 1.1 as the launch. Catalog (source 1), author's history (source 2). |
| 1.1 | 12 June 1990 | Initial launch, according to the author's history (source 2). |
| 1.2 | Before February 1992; exact date unknown | The updater history describes added bank and sprite features. Its relationship to the specific 1.21 update needs confirmation. 1.34 updater (source 3). |
| 1.21 | September 1990 | User-feedback update, according to the author's history (source 2). |
| 1.23 | Before February 1992; exact date unknown | Added the serial extension, sprite compactor and procedure locking, according to the 1.34 updater (source 3). |
| 1.3 | June 1991 | Released alongside the original compiler; added optimized graphics routines. Author's history (source 2), 1.34 updater (source 3). |
| 1.31 | Before February 1992; exact date unknown | The updater describes minor internal changes from 1.3. 1.34 updater (source 3). |
| 1.32 | Before February 1992; exact date unknown | Listed as an eligible installed version; changes not yet established. 1.34 updater (source 3). |
| 1.34 | February 1992; updater foreword dated 3 February | Code cleanup, fixes and music improvements. The author's history says it was finished in February; the foreword date is not necessarily the distribution date. Author's history (source 2), 1.34 updater (source 3). |
| 1.35 | 1993? | An archive catalog (source 4) labels an updater this way. Release status and date require independent confirmation; the 1.36 updater's eligible-version list does not mention 1.35. |
| 1.36 | Around February 1993; updater foreword dated 1 February | The updater describes AA/AGA machine compatibility. Its foreword date is not necessarily the distribution date. 1.36 updater (source 5). |

**Correction to the initial chart:** A secondary summary called one version
`1.2.3`. Both contemporary updater documents call it `1.23`. Whether another
separately numbered `1.2.3` existed remains unverified.

## Compiler and other AMOS products

| Product and version | Reported or estimated date | Short description and evidence |
|---|---|---|
| AMOS Compiler, initial release | June 1991 | Separate compiler for original AMOS, launched with AMOS 1.3. Author's history (source 2). An archive catalog (source 4) labels a disk 1.0; independently verify the exact initial version number. |
| AMOS Compiler 1.34 update | Around February-March 1992 | The author's history reports a compiler update in February; an archived updater catalog entry (source 6) identifies a 1.34 updater. Exact release date unverified. |
| AMOS Compiler 1.36 update | Around February-March 1993 | The 1.36 BASIC updater (source 5), dated 1 February, mentions a 1.36 compiler updater for AA machines. Its exact distribution date is unverified. |
| Easy AMOS, initial release; version number unknown | 23 April 1992 | Beginner-oriented product, per the author's history (source 2). Later version history remains open. |
| AMOS Professional 0.92 | Unknown; possibly before the initial launch | A secondary catalog (source 7) lists it; prerelease or public-release status and date are unverified. |
| AMOS Professional 1.00 | Autumn 1992; association with initial launch is provisional | The author's history (source 2) dates the launch; a secondary catalog (source 7) lists version 1.00. |
| AMOS Professional 1.11 | Unknown | Listed in a secondary catalog (source 7); release date and changes require better evidence. |
| AMOS Professional 1.12 | Before the 2.x compiler package; exact date unknown, possibly 1993 | Listed by a secondary catalog (source 7); an archive catalog (source 8) labels an updater 1993. The compiler manual (source 9) discusses upgrading installations already at 1.12. |
| AMOS Professional 2.00 | Around 1993 | The Professional Compiler package included an update. The manual (source 10) calls the updater version 2.x; the secondary catalog (source 7) lists 2.00. The original `+Version.s` declares 2.00 but does not establish a release date. |
| AMOS Professional Compiler, initial release; version number unknown | Around August 1993 | Separate compiler for Professional. The package included an update to Professional 2.x. Historical summary (source 11), compiler manual (source 10). |

The label `2.x` in the compiler manual is deliberately generic and should not
be counted as a separate exact version. A secondary catalog also mentions
additional `2.0X` patches; their identifiers, authorship, dates and status need
verification before they can be added as individual releases.

## Connection to the selected source

The compiler's included-source check in `+CLib.s` compares the first ten
bytes of the stored `AMOS Basic v134 ` header or the first eight bytes of
`AMOS Pro101v`. Thus it checks the product-name prefix, not the version-like
suffix. The main source-opening path in `+APComp.s` also compares ten and
eight bytes respectively. These observations concern specific static checks;
they do not prove that every matching file, language feature or product
release is compatible.

This distinction helps identify places to investigate compatibility, but does
not decide which old releases or binary formats Rusty Windows must support.
Those compatibility decisions remain outside the scope of this history.

## Future research

- Verify each unknown or approximate date against dated original updater
  documents, announcements, manuals or identifiable disks; record release
  dates separately from document and archive dates.
- Investigate reported 1.35 and Professional 0.92 and later 2.0X patches
  without assuming they were official public releases.
- Establish Easy AMOS and both compiler products' version histories, including
  component versions versus package versions.
- As relevant selected blocks are analyzed, record evidence for particular
  source-format and language-behavior compatibility differences. Confirm
  uncertain behavior with appropriate reference tests rather than inferring
  compatibility from product names.

## Appendix: source descriptions

The version tables contain the relevant findings and their uncertainty.
These external references supply the underlying evidence; their availability
does not grant permission to reproduce their contents.

1. **AMOS BASIC catalog:** A secondary product/version listing, used for the
   provisional 1.0 entry. [Classicamiga catalog](http://www.classicamiga.com/content/view/5028/62/)
2. **Author's AMOS history:** The AMOS manual's historical summary, used for
   reported launches and updates from AMOS 1.1 onward. [A potted history of AMOS](https://amospromanual.dev/01-01-welcome.html#03-a-potted-history-of-amos)
3. **AMOS 1.34 updater:** A contemporary updater text describing earlier
   versions and the 1.34 update; its document date does not prove a release
   date. [About AMOS 1.34](https://discmaster.textfiles.com/view/3278/Aminet%20-%20June%201993%20%5bWalnut%20Creek%5d.iso/aminet/dev/amos/amos134.dms/amos134.adf/About_AMOS_1.34)
4. **Archive catalog:** An archive listing that labels an updater as 1.35;
   its release status and date need independent confirmation. [Belgian Amiga Club archive](https://ia601901.us.archive.org/view_archive.php?archive=/13/items/belgian-amiga-club-adf-collection/BS1%20part%2002.zip)
5. **AMOS 1.36 updater:** A contemporary updater text describing AA/AGA
   compatibility and mentioning a compiler updater. [About AMOS 1.36](https://discmaster.textfiles.com/view/4679/amospdcd.iso/aminet/amos136.dms/in.adf/About_AMOS_1.36)
6. **Compiler updater catalog:** An archived catalog entry identifying a
   1.34 compiler updater; its exact release date remains unverified. [Updater archive](https://archive.org/details/commodore-amiga-cdtv-documents/Commodore%20Amiga%20CDTV/AMOS%20and%20AMOS%20Compiler%20updaters%20v1.34%2019920305)
7. **AMOS Professional catalog:** A secondary listing of Professional
   versions; individual release status and dates require corroboration.
   [Classicamiga catalog](http://www.classicamiga.com/content/view/5027/176/)
8. **Professional 1.12 updater catalog:** An archive entry labeled as an
   updater from 1993, used as an estimated date rather than proof of release.
   [Updater catalog](https://www.planetemu.net/en/rom/commodore-amiga-applications-adf/amos-professional-v1-12-updater-1993-europress-update-disk)
9. **Professional Compiler manual:** A scanned manual discussing upgrading
   installations already at Professional 1.12. [Compiler manual PDF](https://ia601604.us.archive.org/17/items/amos-pro-compiler-manual/Amos%20Pro-Compiler%20-%20Manual-ENG.pdf)
10. **Professional 2.x update instructions:** The manual describes the
    compiler package's Professional update as version 2.x without establishing
    a separate exact version. [Updating AMOS Professional](https://amospromanual.dev/14-02-updating-amos-pro.html)
11. **General historical summary:** A secondary overview used for the
    Professional Compiler's approximate release context. [AMOS history](https://en.wikipedia.org/wiki/AMOS_%28programming_language%29)
