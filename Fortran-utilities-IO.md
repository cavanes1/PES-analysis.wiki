## Required input files for all
* basis.in
* Hd.CheckPoint
* refgeom
* intcfl

## dat.x
Required input files
* geom.all
* energy.all
* fit.in
* names.all

Output files
* energy.dat
* fitener.dat
* hd.dat
* intc.dat
* errener.dat
* cartgrd.*.dat

## findcp.x
Usage: For example, perform search on state 1 using "geom" as starting guess by running `./findcp.x geom 1`

Required input files
* Geometry file (ex. geom)
* findcp.in (example below)
```
&cpsearch
 niter=999
 maxdisp=1d-2
 sadd_search= 'N'
 /
```

Output files
* new.geom
* molden.freq
* hessian (in Cartesian coordinates)
* molden.all
* old.geom

## findmex.x
Usage: For example, perform search on states 1 and 2 using "geom" as starting guess by running `./findmex.x geom 1 2`

Required input files
* Geometry file (ex. geom)
* mexopt.in (example below)
```
&mexopt
maxiter=200
maxd=1.d-2
/
```

Output file: new.geom

## gf.x
Required input files
* energy.all
* geom.all

Output file: hess

## basis.x
Required input files
* basisest.in - has one parameter: NVS_contour
* precursor.xyz
* precursor.hess
* residual.xyz
* residual.hess

Output files:
* InternalCoverage.txt
* NormalCoverage.txt
* basis.txt

## nadvibs.x
Required input files
* precursor.xyz
* precursor.hess
* residual.xyz
* residual.hess

Output file: nadvibs.in

Note: Precursor is the anion, residual is what's left after electron is removed

## traj.x
Need more information on what this does.

Required input files
* traj.all