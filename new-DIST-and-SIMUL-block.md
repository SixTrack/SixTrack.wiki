# `DIST` block + `SIMUL` block

Discussion in GitHub
* issue in `github` by `rdemaria` (Nov 2016): https://github.com/SixTrack/SixTrack/issues/111
* pull request by `phermes` (Feb 2017) with a first user interface: https://github.com/SixTrack/SixTrack/pull/203
* issue in `github` by `vkbo` (Sep 2018) about deployment of `CRLIBM`: https://github.com/SixTrack/SixTrack/issues/661
* (Oct 2018) https://hackmd.web.cern.ch/s/HyIRqtq9X#


# Summary

New **DIST** and **SIMUL** block will replace INIT, SYNC, HION, DIST because parameters are all scattered and often redudantant.

The input will have `keyword[unit]=value` wherever possible. Unit will always be explicit with no default to be more future proof.

Additionally DUMP should add a method to add the fort.90-59 used by postpr (if new postpr will not be ready) and particle distributions reusable by DIST.


## Main Features SIMUL block
*  simulation: turns, total particle
*  reference particle: mass, charge, A,Z, momentum

## Main Features DIST block
* input used by distribution generator:
    * Optics parameter taken from SixTrack for matched beams
    * Optics provided by user for mis-matched beams:
        * twiss parameter (possibly uncoupled E-T or M-R) [uncouple done]
        * A-matrix (`tas` in SixTrack) [to write a Fotran function to pass tas in SI units to C and use that in C]
        * one-turn-matrix (to be normalized by SixTrack internally) [to write a Fortran that takes one-turn map an d use the internal SixTrack routines to get A-matrix (tas)]
    * Closed orbit [done]
    * Dump output in a file [to be done and coordinate between SixTrack, Kyrre and SixTrackLib]
* distribution types:
    * List of subsamples (fraction of total particles)
    * For each degree-of-freedom different distribution
        * Linear scans [done in amplitude in unit of sqrt(emittance/2) at constant angle] 
        * Gaussian distribution [see with Laurie]
        * Uniform distribution [see with Laurie]
        * Matched using linear optics parameters [see with Laurie]
        * Matched using Hamiltonian (for long. space) [see with Laurie]
        * from file physical (binary/ascii) [to be done see above]
        * from file normalized (binary/ascii) [to be done see above]
        * KV?, q-Gaussian
    * and a possible cut [to be done]
    * Or a single file including all particles [to be done]

* have a dump of tracked beam at the end of computation, fully compatible with `DIST`;

##  Column names

| name | units | Description |
|----- | ----  | ----------- |
| X,Y  | m,mm  | Physical transverse coordinates | 
| XN,YN  | sigma  | Linearly normalized coordinates | 
| JX,JY  | sigma^2  | Amplitudes x=sqrt(2J_x\betx)cos(phix+mux)... emittance=<J_x>| 
| AX,AY  | sigma  | Amplitudes A_x=sqrt(2Jx)... | 
| PHIX,PHIY  | rad, degree  | Phase x=sqrt(2J_x\betx)cos(phix+mux)... |
| SIGMA  | m, mm | sigma=s-beta0 c t (SIXTRACK)|
| TAU  | m, mm | tau=s/beta0-c t  (MADX T)|
| ZETA | m, mm | zeta=beta(s/beta0-c t)  conjugate with delta (SIXTRACK DA)|
| DELTA | m,1| | delta = (P-P0)/P0|
| PTAU  | m, mm | pt=(E-E0)/P0c  (MADX PT)|
| ENERGY | ev,keV,Mev,Gev| |
| P0C | ev,keV,Mev,Gev| |
| KINETIC | ev,keV,Mev,Gev| |
| MASS|  ev,keV,Mev,Gev| mass |
| CHARGE|  e | charge |
| A|  da| Atomic mass |
| Z|  da| Atomic number |
| MASS0|  ev,keV,Mev,Gev| Reference mass |
| CHARGE0|  e | Reference charge |
| A0|  da| Reference Atomic mass |
| Z0|  da| Reference Atomic number |

## Mockup user interface


```
SIMULATION
TURNS=<turns>
PARTICLES=<number_of_particle>
REFERENCE MASS0=<value> CHARGE0=<value> A=value Z=<value> momentum=<value>
NEXT

DISTRIBUTION
//OPTIONAL INPUT PARAMETERS
//EMITTANCE MODE  VALUE UNIT
EMITTANCE   1           1.3903e-6  [mm]// or [m]
EMITTANCE   2           1.3903e-6  [mm]// or [m]
EMITTANCE   3           2.5E-09  [eVs] // 
TWISS      betx[m]=123, bety[m]=1354., ...       // 
ONETURNMAP r11,r12...   //
AMATRIX    b11,a11,b12,a12...
CLOSEDORBIT (ADDED| X[mm] xp[m] y[mm] yp[m] ...)
BACKTRACK S (EXACT|EXPANDED)
DUMP FILENAME (BINARY|ASCII, NORMALIZED, PHYSICAL)
FORMAT format // column names 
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