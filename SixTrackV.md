# Draft release notes

Version 5.0.0:
 * Support for quad and single precision -- DONE except CRLIBM
 * Added `mathlib_bouncer` module, which removes the necessity of writing almost every mathematical expression twice -- Mostly done, but missing choice between round up / down / nearest / zero
 * Fortran 2008 everywhere -- Mostly done, but some warnings remain (ENTRY, computed GOTO)
 * Freeform Fortran everywhere -- DONE, but check various obscure options.
 * Online aperture check for collimation -- Included and works, but needs to be (1) checked vs. the old version and (2) needs code improvements; currently it is modifying the sequence on the fly.
 * FLUKA coupling / BDEX -- FLUKA is included but broken, probably relies on 32-bit libraries. Needs to be merged with BDEX. Needs Alessios input for FLUKA.
 * Modules for the global variables, dynamic array allocation ala DYNK. Possibly, check and change index order to help vectorization. -- Kyrre will do it
 * ROOT / XROOTD (EOS) -- needs a new input block, needs new compilation flag (done), needs integration with collimation(James), postprocessing (Kyrre), etc.
 * Testing -- needs better coverage in MASTER first, then see that this still works with current version and WHERE and WHY it breaks.
 * Benchmarks -- How much faster, where is it faster
 * Synchrotron radiation?
 * Update CRLIBM to newest version.
 * Ion tracking merging (to be started).
 * Crystals merging (contact Daniele) to be started.

Features to possibly remove:
 * BPM (check with Rogelio) (to be discussed at the section meeting)
 * TIME (crude DYNK for MULTIPOLE) (agreed)
 * RHIC collimation stuff and BNL elens (Talk with GRD and Miriam)

# Frozen, please do not touch in MASTER:
 * FMA: Moved into new file (Kyrre)
 * DUMP: : Moved into new file (Kyrre)
 * Collimation: Reflowed, significant changes to common blocks, made into a module (James, Kyrre)
 * CRLIBM: Interface completely changed -- see bouncy_castle.s90 (Kyrre)
 * Postprocessing code: Moved to a different file.