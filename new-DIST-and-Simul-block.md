

# `DIST` block + `SIMUL` block

Discussion in GitHub
* issue in `github` by `rdemaria` (Nov 2016): https://github.com/SixTrack/SixTrack/issues/111
* pull request by `phermes` (Feb 2017) with a first user interface: https://github.com/SixTrack/SixTrack/pull/203
* issue in `github` by `vkbo` (Sep 2018) about deployment of `CRLIBM`: https://github.com/SixTrack/SixTrack/issues/661
* (Oct 2018) https://hackmd.web.cern.ch/s/HyIRqtq9X#


# Summary

New **DIST** and **SIMUL** block will replace INIT, SYNC, HION, DIST because parameters are all scattered and often redudantant.

Additionally DUMP should add a method to add the fort.90-59 used by postpr and particle distributions reusable by DIST.

```
TRACKING PARAMETERS-----------------------------------------------------
100000 0 30 2.24807 2.69768 0 1
1 1 0 1 2
0 0 1 1 1000 50000 2
NEXT
INITIAL COORDINATES-----------------------------------------------------
        2 0. 0. 0.333332 0
        0.
        0.
        0.
        0.
        0.
        0.00027
        .000001
        0.
        0.
        0.
        0.
        0.00027
        36900000.0
        36900000.0
        36900000.0

SYNCHROTRON OSCILLATIONS--------'PLACE AFTER TRACKING PARAMETERS'-------
      35640 .000347 16. 0. 26658.883200 938.272013 1 [only mass needed]
      1.       1.
HION
208 82 193.687690162648
NEXT
```



## Main Features SIMUL block
*  simulation: turns, total particle [1]
*  reference particle: mass, charge, A,Z, momentum [1]

[1] could to DIST block instead


## Main Features DIST block
* input used by distribution generator:
    * Optics parameter taken from SixTrack for matched beams
    * Optics provided by user for mis-matched beams:
        * twiss parameter (possibly uncoupled E-T or M-R)
        * A-matrix (`tas` in SixTrack)
        * one-turn-matrix (to be normalized by SixTrack internally);
    * Closed orbit
    * Dump output in a file
* distribution types:
    * List of subsamples (fraction of total particles)
    * For each degree-of-freedom different distribution
        * linear scans
        * Gaussian distribution
        * Uniform distribution
        * Matched using linear optics parameters
        * Matched using Hamiltonian (for long. space) 
        * from file physical (binary/ascii)
        * from file normalized (binary/ascii)
        * KV?, q-Gaussian
    * and a possible cut
    * Or a single file including all particles.

* have a dump of tracked beam at the end of computation, fully compatible with `DIST`;

## Mockup user interface

```
SIMULATION
TRACK turns, number_of_particle
REFERENCE mass, charge, A,Z, momentum
NEXT

DISTRIBUTION
//INPUT PARAMETERS
EMITTANCE   1           1.3903e-6
EMITTANCE   2           1.3903e-6
EMITTANCE   3           2.5E-09
TWISS      betx, bety, ...
ONETURNMAP r11,r12...
AMATRIX    b11,a11,b12,a12...
CLOSEDORBIT (ADDED| x xp y yp ...)
BACKTRACK S (EXACT|EXPANDED)
DUMP FILENAME (BINARY|ASCII, NORMALIZED, PHYSICAL)
FORMAT format // can put column names 
READ filename // take priority over degree of freedom
// DISTRIBUTION TYPE
FRACTION  fraction
// DEGREE OF FREDOMS CHARGE, MASS, A , Z, X, JX, PHIX, .... 
// DISTTYPE FLAT, GAUSSIAN, FILE, MATCHED, MATCH_HAMILTON, COSTANT
X        FLATC      5.500000D+00    5.550000D+00  
XP ....      
....
CUT [X,Y,...., JX,JY[sigma]] min max....
NEXT
```

## Example 1 (DA calculations)

```
SIMULATION
/                   mass, charge,   A,    Z, momentum (7Z TeV/c)
REFERENCE 938.272013      1  1    1  6500000.0 
/      turns, total particles
TRACK  100000   64
NEXT
/
DISTRIBUTION
//INPUT PARAMETERS
EMITTANCE   1           2.5e-6    //Normalized [m]
EMITTANCE   2           2.503e-6  //Normalized [m]
/          BETAX           ALFX            DX            DPX       BETAY          ALFY            DY              DPY
TWISS      156.921221293   2.11599999399   0.2973032402 -0.0030478 78.0330611129 -1.08169977617  -0.1155854323 -0.0011203
CLOSEDORBIT  0.0   0.0   0.0   0.0  0.0   0.0
DUMP FILENAME BINARY NORMALIZED
// DISTRIBUTION TYPE
SUBSAMPLE  1
JX       LINEAR    2.0   4.0 / [sigma]
PHIX     CONSTANT  0
JY       LINEAR    2.0   4.0 / [sigma]
PHIX     CONSTANT  0
DELTA    CONSTANT  0.00027
SIGMA    CONSTANT  0
SUBSAMPLE  2 /second pair
JX       LINEAR    2.0   4.0 / [sigma]
PHIX     CONSTANT  0.001
JY       LINEAR    2.0   4.0 / [sigma]
PHIX     CONSTANT  0
DELTA    CONSTANT  0.00027
SIGMA    CONSTANT  0
NEXT
DUMP
POSTPR 1000 / produce fort.90 every 1000 turns
NEXT
```

## Example 2 (Collimation - ions)

```
SIMULATION
/                   mass, charge,   A,    Z, momentum (7Z TeV/c)
REFERENCE 120.0466742540      54  129    54  378000.0 
/      turns, skip for io, total particles
TRACK  2000         40000          200000
NEXT
/
DISTRIBUTION
//INPUT PARAMETERS
EMITTANCE   1           1.3903e-6
EMITTANCE   2           1.3903e-6
EMITTANCE   3           2.5E-09
/          BETAX           ALFX            DX            DPX       BETAY          ALFY            DY              DPY
TWISS      156.921221293   2.11599999399   0.2973032402 -0.0030478 78.0330611129 -1.08169977617  -0.1155854323 -0.0011203
CLOSEDORBIT  0.0   0.0   0.0   0.0  0.0   0.0
/         negative means forward?
BACKTRACK 1.04 EXACT
DUMP FILENAME BINARY PHYSICAL
// DISTRIBUTION TYPE
SUBSAMPLE  1
// DEGREE OF FREDOMS CHARGE, MASS, A , Z, X, JX, PHIX, .... 
// DISTTYPE FLAT, GAUSSIAN, FILE, MATCHED, MATCH_HAMILTON, COSTANT
/ want a distribution flat in radius in X-XP
/ a dist flat in x and flat in xp is 2D-uniform on a rect domain...
JX        UNIFORM      5.45    5.49   / [sig]
PHIX      UNIFORM      0.0     360.0  / [degs]
JY        GAUSS        0.0     3.0    / [sig]
PHIY      UNIFORM      0.0     360.0  / [degs]
DELTA     CONSTANT     1.0E-4  / []
SIGMA     CONSTANT     1.0     / [mm]
/
CUT      JX        5.45   1000
NEXT
```

## Example 4 (...)
## Example 5 (...)
## Example 6 (...)



## Possible code structure
```
      DO II=1,NPART
      
 1980    CONTINUE
 
*        - sample normalised coordinates (CSI(6)) of a particle:
         CALL SMPNOR( CSI, II )
         
*        - de-normalise coordinates (PARCOR(6)):
         CALL DENORM( PARCOR, CSI )
         
*        - check geometrical acceptance (before offset):
         IF ( LGEOAC ) THEN
            LGOREJ=GEOREJ( PARCOR, GACMIN, GACMAX, GACGIV, GACABS,
     &                     GACAFT, .FALSE. )
            IF ( LGOREJ ) GOTO 1980
         ENDIF
         
*        - add offset (in case)
         IF ( LOFFST ) THEN
            CALL ADDOFS( PARCOR, PARCOR )
*           check geometrical acceptance (after offset):
            IF ( LGEOAC ) THEN
               LGOREJ=GEOREJ( PARCOR, GACMIN, GACMAX, GACGIV, GACABS,
     &                        GACAFT, .TRUE. )
               IF ( LGOREJ ) GOTO 1980
            ENDIF
         ENDIF
         
*        - perform s-shift (in case)
         IF ( LDSHFT ) THEN
*           - write original distribution
            WRITE(LUNNOS,1983) II, 1, 1.0D+00, PARCOR(1), PARCOR(3), 
     &                                0.0D+00, PARCOR(2), PARCOR(4), 
     &                      1.0D+00, NUCAA, NUCZZ, PMASS, PARCOR(6), 
     &                                            PARCOR(5)*1.0D-09
         ENDIF
         IF ( LSSHFT ) CALL APSSFT( PARCOR, BET0 )
         
*        - in case, dump normalised coordinates
         IF ( LDMPNR ) WRITE(LUNNOR,1982) ( CSI(JJ), JJ=1, NDIMEN )

*        - print real phase-space coordinates in output file:
         IF ( LDMPRL) WRITE(LUNOUT,1983) II, 1, 1.0D+00, PARCOR(1), PARCOR(3), 
     &                             0.0D+00, PARCOR(2), PARCOR(4), 
     &                1.0D+00, NUCAA, NUCZZ, PMASS, PARCOR(6), 
     &                PARCOR(5)*1.0D-09
```