There are **3** versions of `FIRE`:
- Polynomial version, located at `M/FIRE`
```
M/FIRE -h
```
```
---------------------------------------------------------------
Version: 2024/05/01 (based on v6.5)
Supported commond line options:
---------------------------------------------------------------
-c <fn>: config file name.
-prime <n>: prime index, higher priority than config file.
-t1 <n|n1,n2>: threads at 1st level, n1-forward & n2-backward.
-t2 <n|n1,n2>: threads at 2nd level, n1-forward & n2-backward.
-t3 <n|n1,n2>: threads at 3rd level, n1-forward & n2-backward.
-lmt2 <n|n1,n2>: limit to activate -t2, (n terms).
-lmt3 <n|n1,n2>: limit to activate -t3, (n terms).
-len <n>: set length limit to activate -t3, (a term).
-ifm <n>: instruction flow mode, 0-auto | 1-prime | 2-poly.
-dbo: DB exported to and imported from file to save memory.
-re:  continue to run from the saving point (imply -dbo).
-skip: just by pass if .tables exists.
-var <x1=v1,x2=v2>: to set x1->v1 and x2->v2, using ',' or '|'
    e.g., -var "d=11/5,m=1", higher priority than config file.
-variables: just the same as -var.
-suffix <abc>: append '-abc' to filename of db/tables.
-sector <n>: only run the sector where num can be 0, >0 or <0.
             use n=0 to list the needed sectors in next run.
-ft <n>: call flint_set_num_threads(n) if n>1.
-oo: the same output as official FIRE, e.g., 4/2 may appear.
---------------------------------------------------------------
```

- Rational version, located at `Q/FIRE`
```
Q/FIRE -h
```
```
---------------------------------------------------------------
Version: 2024/05/01 (based on v6.5)
Supported commond line options:
---------------------------------------------------------------
-c <fn>: config file name.
-prime <n>: prime index, higher priority than config file.
-t1 <n|n1,n2>: threads at 1st level, n1-forward & n2-backward.
-t2 <n|n1,n2>: threads at 2nd level, n1-forward & n2-backward.
-t3 <n|n1,n2>: threads at 3rd level, n1-forward & n2-backward.
-lmt2 <n|n1,n2>: limit to activate -t2, (n terms).
-lmt3 <n|n1,n2>: limit to activate -t3, (n terms).
-len <n>: set length limit to activate -t3, (a term).
-ifm <n>: instruction flow mode, 0-auto | 1-prime | 2-poly.
-dbo: DB exported to and imported from file to save memory.
-re:  continue to run from the saving point (imply -dbo).
-skip: just by pass if .tables exists.
-var <x1=v1,x2=v2>: to set x1->v1 and x2->v2, using ',' or '|'
    e.g., -var "d=11/5,m=1", higher priority than config file.
-variables: just the same as -var.
-suffix <abc>: append '-abc' to filename of db/tables.
-sector <n>: only run the sector where num can be 0, >0 or <0.
             use n=0 to list the needed sectors in next run.
-ft <n>: call flint_set_num_threads(n) if n>1.
-oo: the same output as official FIRE, e.g., 4/2 may appear.
---------------------------------------------------------------
```

- Float version, located at `F/FIRE`
```
F/FIRE -h
```
```
---------------------------------------------------------------
Version: 2024/05/01 (based on v6.5)
Supported commond line options:
---------------------------------------------------------------
-c <fn>: config file name.
-prime <n>: prime index, higher priority than config file.
-t1 <n|n1,n2>: threads at 1st level, n1-forward & n2-backward.
-t2 <n|n1,n2>: threads at 2nd level, n1-forward & n2-backward.
-t3 <n|n1,n2>: threads at 3rd level, n1-forward & n2-backward.
-lmt2 <n|n1,n2>: limit to activate -t2, (n terms).
-lmt3 <n|n1,n2>: limit to activate -t3, (n terms).
-len <n>: set length limit to activate -t3, (a term).
-ifm <n>: instruction flow mode, 0-auto | 1-prime | 2-poly.
-dbo: DB exported to and imported from file to save memory.
-re:  continue to run from the saving point (imply -dbo).
-skip: just by pass if .tables exists.
-var <x1=v1,x2=v2>: to set x1->v1 and x2->v2, using ',' or '|'
    e.g., -var "d=11/5,m=1", higher priority than config file.
-variables: just the same as -var.
-suffix <abc>: append '-abc' to filename of db/tables.
-sector <n>: only run the sector where num can be 0, >0 or <0.
             use n=0 to list the needed sectors in next run.
-ft <n>: call flint_set_num_threads(n) if n>1.
-oo: the same output as official FIRE, e.g., 4/2 may appear.
-fp <n>: set 2^n as float precision.
---------------------------------------------------------------
```

