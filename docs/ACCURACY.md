# Accuracy

This document states, for each part of the engine:

* what the engine computes, and to which model;
* how it was verified (the CTest that certifies it, against which
  independent reference);
* where binary64 or model limits set the floor.

Figures are maxima over the fixtures unless stated otherwise.

## 1. Principles

* **Complete published models.** Series are evaluated with all of their
  published terms. This covers:
  * VSOP87A (42 520 terms);
  * ELP 2000-82B;
  * IAU 2000A/2006 nutation;
  * Fairhead–Bretagnon TDB;
  * the Hipparcos catalogue.

  Nothing is rounded or truncated. Where a value can only be represented to
  binary64 precision, the limit is stated here.
* **No silent substitution.** A model, body or centre that is not available
  is an error (`JME_ERR` with a message), not a fallback. The single opt-in
  exception is the JPL centre policy (§3).
* **Memoisation is exact.** The $\mathrm{TDB}-\mathrm{TT}$ and nutation series are memoised per
  thread on the exact input doubles. A hit returns the bit-identical value,
  so caching never changes a result.

## 2. Apparent places (JPL engine)

The pipeline (ERFA-based, `src/calc.c`, `src/astrometry.c`) applies:

* light time iterated to convergence, with the retarded epoch carried as a
  two-part date, not rounded;
* gravitational deflection by the Sun, Jupiter and Saturn systems, plus the
  Earth for topocentric observers;
* special-relativistic annual aberration with the barycentric observer
  velocity (diurnal aberration included for topocentric observers);
* frame bias, precession and nutation of the selected models (IAU 2006 /
  IAU 2000A with the P03 adjustments for the `IAU2006A` preset).

| Check | Reference | Result |
|---|---|---|
| 130 apparent places: ICRS, J2000, of date, ecliptic (`apparent_reference`) | Skyfield + ERFA, DE440s | max $0.0087\thinspace \mathrm{mas}$ |
| Fixed stars, 5 frames incl. FK5-only stars (`star_reference`) | ERFA `pmsafe`/`atci13`/`fk52h` | max $0.0004\thinspace \mathrm{mas}$ |
| VSOP87A, 90 official check epochs (`vsop87_reference`) | IMCCE `vsop87.chk` | $5 \times 10^{-11}\thinspace \mathrm{au}$ |

**Rates** come from a five-point central difference of the complete
reduction (step $0.01\thinspace \mathrm{d}$). The truncation error is about $10^{-11}$ relative,
below the $\sim 10^{-8}$ relative noise floor of binary64 series evaluation.

**Default frame models.** For compatibility, the defaults remain IAU 1976
precession and IAU 1980 nutation without frame bias. They differ from IAU
2006/2000A by about $0.3''$ per century ($52\thinspace \mathrm{mas}$ in 2023). For modern work,
select the `IAU2006A` model token (`jme_set_astro_models("IAU2006A", 0)`).

### 2.1 Precession models

| Model | Source | Construction |
|---|---|---|
| `IAU_1976` | Lieske et al. 1977 | ERFA `pmat76` |
| `IAU_2000` | IAU 2000 (Mathews et al. 2002 rate corrections) | ERFA `bp00` |
| `IAU_2006` | Capitaine et al. 2003 (P03) | ERFA `bp06` |
| `VONDRAK_2011` | Vondrák, Capitaine & Wallace 2011/2012, valid $\pm 200\thinspace 000\thinspace \mathrm{yr}$ | ERFA `ltp` |
| `LASKAR_1986` (`PREC=LASKAR1986`) | Laskar 1986, *A&A* 157, 59: Table 5 Earth $q + ip$ (ecliptic), Table 8 $p_A$ and $\varepsilon_A$ (NGT), eq. 35 $\varepsilon_0 = 84381.448''$; erratum *A&A* 164, 437 affects neither table | $P = R_1(-\varepsilon_A)\thinspace R_3(-(\Pi_A + p_A))\thinspace R_1(\pi_A)\thinspace R_3(\Pi_A)\thinspace R_1(\varepsilon_0)$, with $\pi_A = 2\arcsin\lvert\zeta\rvert$ and $\Pi_A = \arg\zeta$ |

Laskar 1986 verification:

* The 40 coefficients were checked one by one against the ADS scans (pp. 64 and 68).
* The construction, given the IAU 2006 angles of ERFA `p06e`, reproduces
  ERFA `bp06` to $4 \times 10^{-12}\thinspace \mathrm{rad}$ over $\pm 100\thinspace \mathrm{yr}$.
* The C matrix matches an independent Python evaluation
  (`tools/gen_laskar1986_fixtures.py`) to $2.2 \times 10^{-16}$ at 12 epochs from $-5000$
  to $+5000\thinspace \mathrm{yr}$.
* Measured differences:
  * IAU 1976, which has the same $5029.0966''/\mathrm{cy}$ rate: $0.0026''$ at $-100\thinspace \mathrm{yr}$
    and $0.0020''$ at $+100\thinspace \mathrm{yr}$.
  * Vondrák 2011: $2.3''$ at $-1000\thinspace \mathrm{yr}$, $3.6''$ at $+1000\thinspace \mathrm{yr}$, $11.0''$ at $-5000\thinspace \mathrm{yr}$
    and $14.0''$ at $+5000\thinspace \mathrm{yr}$.
* Laskar states a precision of $0.1''$ after $1000\thinspace \mathrm{yr}$ and a few arcseconds
  after $10\thinspace 000\thinspace \mathrm{yr}$. The series is a polynomial, so it is not meant for
  $\lvert t \rvert > 10\thinspace 000\thinspace \mathrm{yr}$.
* The mean obliquity used for ecliptic output is still selected by the
  obliquity model. Select a matching one, since Laskar's $\varepsilon_A$ is internal to
  the matrix.

## 3. JPL centres

The DE4xx planetary kernels hold system **barycentres** for Mars to Pluto;
the planet centres are in the satellite kernels (`mar097`, `jup365`, …).

* The default policy, **STRICT**, refuses a planet-centre request that the
  loaded kernels cannot answer.
* `jme_set_jpl_center_policy(JME_JPL_CENTER_BARYCENTER)` (model token
  `JPL_CENTER=BARYCENTER`) opts in to the system barycentre. This is never
  silent: `jme_calc_resolve_engine` reports the substitution.

The barycentre-to-centre offset as seen from the Earth is approximately:

| System | Offset |
|---|---|
| Mars | $< 0.001\thinspace \mathrm{mas}$ |
| Jupiter | $\le 0.08''$ (Galilean moons, $\sim 230\thinspace \mathrm{km}$) |
| Saturn | $\le 0.05''$ (Titan) |
| Uranus | $\le 0.004''$ |
| Neptune | $\le 0.004''$ (Triton) |
| Pluto | $\le 0.11''$ (Charon, $\sim 2350\thinspace \mathrm{km}$) |

## 4. Time

See `TIME_SCALES.md`.

* $\mathrm{TT} \leftrightarrow \mathrm{TDB}$ uses the full Fairhead–Bretagnon series. The topocentric term
  ($\le 2\thinspace \mu\mathrm{s}$) is not applied.
* UTC conversions refuse dates beyond the leap-second table. On the last
  covered day the known offset is kept, because no leap second is announced;
  see `TIME_SCALES.md` §3.
* $\Delta T$ model joins are published discontinuities, kept as published:
  * $0.22\thinspace \mathrm{s}$ at the 1973 IERS start;
  * $358\thinspace \mathrm{s}$ at $-720$ (SMHZ parabola/spline).
* $\Delta T$ itself is the dominant uncertainty for historical UT. The SMHZ
  uncertainty is about $1\thinspace \mathrm{h}$ at $-1000$.

## 5. Events

| Event | Construction | Verification |
|---|---|---|
| Rise, set, transit | Illinois refinement to $10^{-10}\thinspace \mathrm{d}$ on full topocentric apparent places with refraction (`riseset_reference`) | Skyfield, 320 events: worst $0.16\thinspace \mathrm{ms}$ |
| Solar eclipses, global | Generalised Besselian elements: WGS84 3-D observer, P1/P4, U1/U4, C1/C2, hybrid transitions | NASA canon (10 eclipses): observed within $0.5\thinspace \mathrm{s}$ ($2\thinspace \mathrm{s}$ test tolerance) and $0.1^\circ$ |
| Solar eclipses, local | Per-instant topocentric radii; contacts by root finding | Same contact code as local occultations (certified above) |
| Lunar eclipses | Danjon shadow: Earth radius at latitude $45^\circ$ ($0.998340\thinspace a$), shadow radii enlarged by $1/85$ | NASA canon (228 eclipses, 2001–2100): greatest eclipse $2.3\thinspace \mathrm{s}$, magnitude $0.0007$ |
| Occultations of planets and stars by the Moon (`occult_reference`) | Generalised Besselian construction (§5.1). Stars use a cylinder shadow; local contacts by Illinois root finding | Independent Skyfield + DE440s generator (27 local, 8 global): local contacts $0.08\thinspace \mathrm{ms}$; global P1/P4 $7.9\thinspace \mathrm{ms}$ (test tolerances $2/10/50\thinspace \mathrm{ms}$) |
| Houses (`houses_reference`) | Closed forms from the house definitions | Independent vector geometry, 2354 sets: $2.3 \times 10^{-13}{}^\circ$ |

### 5.1 Contact geometry for eclipses and occultations

A contact is the instant at which the limbs of two bodies are tangent as
seen by the observer. The exact condition can be stated in the barycentric
frame: the angle between the **astrometric** directions (light time and
deflection, **no aberration**) equals the sum or difference of the
geometric angular radii $\arcsin(R/d)$. Aberration is a direction-dependent
transformation of the sky, so it does not preserve angles between two
directions:

* differential aberration of the pair is $\kappa \cdot \mathrm{sep} \approx 0.09''$, about $0.15\thinspace \mathrm{s}$;
* using the aberrated geocentric Moon vector as a *position* in the
  Besselian frame shifts the shadow by $(R_{\oplus}/d) \cdot 20'' \approx 0.3''$, about $0.6\thinspace \mathrm{s}$.

The solar-eclipse and occultation contact code therefore uses astrometric
places (`JME_EVENTS_GEOMETRY_FLAGS` in `src/events.c`). Altitudes used for
visibility keep full apparent places with refraction.

Lunar-eclipse shadow (retarded shadow). Let a contact be observed at the
geocentre at time $t$, and let $\tau = d_{\mathrm{Moon}}/c$ (about $1.28\thinspace \mathrm{s}$). The light leaving
the Moon left at $t - \tau$. The shadow on the Moon at that instant was cast by
light grazing the Earth at $t - 2\tau$, so its axis runs through $E(t - 2\tau)$ along
the light-time-corrected Sun direction of that epoch. Relative to the
astrometric Moon, the axis is therefore displaced by $2\tau \cdot v_E$, where $v_E$ is
the barycentric velocity of the Earth (about $77\thinspace \mathrm{km}$, or $41''$ at the Moon).
The engine forms the shadow from the apparent Moon and the negated apparent
Sun. Each annual aberration term contributes $\tau \cdot v_E$ with the same sign, so
this construction equals the retarded model to first order in $v/c$. The
residual second-order terms are below $0.1''$.

Measured against all 228 eclipses of the NASA Five Millennium Catalog
(Espenak & Meeus 2009), 2001–2100, compared in TD at greatest eclipse
(DE440s, catalog times rounded to 1 s):

| Shadow construction | worst $\lvert \Delta t \rvert$ | mean $\Delta t$ | worst $\lvert \Delta$ umbral mag $\rvert$ |
|---|---|---|---|
| apparent Moon − apparent Sun (engine) | 2.3 s | −0.04 s | 0.0007 |
| explicit retardation: astrometric, axis at E(t−2τ), Sun at t−2τ | 2.5 s | −0.24 s | 0.0007 |
| astrometric, no retardation | 91.8 s | +78.3 s | 0.0028 |
| geometric, no light time | 44.7 s | +37.8 s | 0.0017 |

The two constructions with retardation agree with each other within 0.2 s
and with the catalog within its rounding. Both constructions without it are
rejected. `tests/test_lunar_eclipse_canon.c` asserts all 228 eclipses
(tolerances 3 s and 0.0015 in magnitude) through the public
`jme_lun_eclipse_when` and `jme_lun_eclipse_how`. The data are in
`tools/data/NASA_LEcat5_2001-2100.txt` and the generator is
`tools/gen_lunar_eclipse_canon_fixtures.py`.

### 5.2 Floors

Contact times are roots of a smooth function evaluated with $\sim 10^{-12}$ relative
noise. Near grazing contacts, the root becomes ill-conditioned: the time
error grows as the inverse of the relative velocity across the limb, and at
exact grazing the contact pair merges and disappears.
