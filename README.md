# isochrones
The repository contains a library pf isochrone spectra. <br>
It is composed ofseveral directories:

- directory SPEC that contains several subdirectories, each containing
a set of detailed spectra for a given metallicity, age, and rotational status.
For instance, directory
*iso_Z0004t6.7R* contain spectra for all mass-points of the isochrone
with metallicity Z=0.004, log age=6.7 yrs, and with rotation. <br>
So far, isochrone spectra  for only one metallicity, Z=0.004, with rotation,
for all 5 ages, log t = 6.0, 6.3, 6.5, 6.7, and 7.0 are included.
It is planned to eventually include all 30 isochrones described in the
Hubeny & Heap (2023) paper. The paper is included in the directory *docs*.

- the TABS directory, which contains a table of parameters of each isochrone
in the library as taken or derived from the Geneva isochrones. 

- the IMFSALP directory containing the gzipped IMF-integrated spectrum
for all 30 isochrones, with the Salpeter power-low exponent alpha=-2.35. The
individual files have names of the isochrone with the extension, *.imfsalp*,
e.g. *Z002t6.7R.imfsalp*. 

- the IMF1.35 directory, which contains the gzipped IMF-integrated spectrum
of each isochrone assuming a top-heavy IMF with alpha=-1.35.

- the IMF_MIN10 directory, which contains IMF-integrated spectra of each isochrone,
but with minimum mass 10 M_solar.

- directory *docs*: 
contains file *manual.pdf*, the paper (Hubeny & Heap, 2023, arXiv:2309.01024)),
serving as a detailed user's guide to the presented spectral libraries.
It provides a description of the physical basis and numerical procedures used
to create the library. However, the section about obtaining the library (Sec.4)
is no longer valid, and is replaced by the present site (so far only partly).
