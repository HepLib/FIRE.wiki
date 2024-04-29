There are **3** versions of `FIRE`:
- Polynomial version, located at `M/FIRE`
  ```
  M/FIRE -h
  ```

    ```
    ---------------------------------------------------------------
    Version: 2024/04/28 (based on 6.5)
    ------------------
    Supported options: 
    ------------------
    -c <fn>: to provide config file name.
    -prime <num>: set prime index, higher priority than config file
    -t1 <num>: set threads for forward-stage.
    -t2 <num>: set threads for backward-stage.
    -t <num>: to set both -t1/-t2, lower priority than -t1/-t2.
    -lt1 <num>: set 2nd threads in each t1 run.
    -lt2 <num>: set 2nd threads in each t2 run.
    -lt <num>: to set both -lt1/-lt2, lower priority than -lt1/-lt2.
    -lmt1 <num>: set limit to activate -lt1.
    -lmt2 <num>: set limit to activate -lt2.
    -lmt <num>: to set both -lmt1/-lmt2, lower priority than -lmt1/-lmt2.
    -ltm <num>: to set lt mode in forward-stage, non-zero for cached mode.
    -mode <num>: to set instruction flow mode in forward state, 0-auto, 1-prime, 2-poly.
    -dbo: DB exported to and imported from file to save memory.
    -re: will continue to run from the saving point (imply -dbo).
    -skip: just by pass if the .tables exists.
    -var <x1=v1,x22=v2>: to set x1->v1 and x2->v2, seperated by ',' or '|',
        e.g., -var "d=11/5,m=1", higher priority than config file.
    -variables: just the same as -var.
    -suffix <abc>: append '-abc' to filename of db/tables.
    -sector <num>: only run the sector where num can be 0, >0 or <0.
        using num=0 to list the needed sector in next run.
    -ft <num>: call flint_set_num_threads(num) if num>1.
    -oo: the same output as official FIRE, i.e., 4/2 may appear.
    ---------------------------------------------------------------
    ```

- Rational version, located at `Q/FIRE`
  ```
  Q/FIRE -h
  ```
  
    ```
    ---------------------------------------------------------------
    Version: 2024/04/28 (based on 6.5)
    ------------------
    Supported options: 
    ------------------
    -c <fn>: to provide config file name.
    -prime <num>: set prime index, higher priority than config file
    -t1 <num>: set threads for forward-stage.
    -t2 <num>: set threads for backward-stage.
    -t <num>: to set both -t1/-t2, lower priority than -t1/-t2.
    -lt1 <num>: set 2nd threads in each t1 run.
    -lt2 <num>: set 2nd threads in each t2 run.
    -lt <num>: to set both -lt1/-lt2, lower priority than -lt1/-lt2.
    -lmt1 <num>: set limit to activate -lt1.
    -lmt2 <num>: set limit to activate -lt2.
    -lmt <num>: to set both -lmt1/-lmt2, lower priority than -lmt1/-lmt2.
    -ltm <num>: to set lt mode in forward-stage, non-zero for cached mode.
    -mode <num>: to set instruction flow mode in forward state, 0-auto, 1-prime, 2-poly.
    -dbo: DB exported to and imported from file to save memory.
    -re: will continue to run from the saving point (imply -dbo).
    -skip: just by pass if the .tables exists.
    -var <x1=v1,x22=v2>: to set x1->v1 and x2->v2, seperated by ',' or '|',
        e.g., -var "d=11/5,m=1", higher priority than config file.
    -variables: just the same as -var.
    -suffix <abc>: append '-abc' to filename of db/tables.
    -sector <num>: only run the sector where num can be 0, >0 or <0.
        using num=0 to list the needed sector in next run.
    -ft <num>: call flint_set_num_threads(num) if num>1.
    -oo: the same output as official FIRE, i.e., 4/2 may appear.
    ---------------------------------------------------------------
    ```
- Float version, located at `F/FIRE`
  ```
  F/FIRE -h
  ```

    ```
    ---------------------------------------------------------------
    Version: 2024/04/28 (based on 6.5)
    ------------------
    Supported options:
    ------------------
    -c <fn>: to provide config file name.
    -prime <num>: set prime index, higher priority than config file
    -t1 <num>: set threads for forward-stage.
    -t2 <num>: set threads for backward-stage.
    -t <num>: to set both -t1/-t2, lower priority than -t1/-t2.
    -lt1 <num>: set 2nd threads in each t1 run.
    -lt2 <num>: set 2nd threads in each t2 run.
    -lt <num>: to set both -lt1/-lt2, lower priority than -lt1/-lt2.
    -lmt1 <num>: set limit to activate -lt1.
    -lmt2 <num>: set limit to activate -lt2.
    -lmt <num>: to set both -lmt1/-lmt2, lower priority than -lmt1/-lmt2.
    -ltm <num>: to set lt mode in forward-stage, non-zero for cached mode.
    -mode <num>: to set instruction flow mode in forward state, 0-auto, 1-prime, 2-poly.
    -dbo: DB exported to and imported from file to save memory.
    -re: will continue to run from the saving point (imply -dbo).
    -skip: just by pass if the .tables exists.
    -var <x1=v1,x22=v2>: to set x1->v1 and x2->v2, seperated by ',' or '|',
        e.g., -var "d=11/5,m=1", higher priority than config file.
    -variables: just the same as -var.
    -suffix <abc>: append '-abc' to filename of db/tables.
    -sector <num>: only run the sector where num can be 0, >0 or <0.
        using num=0 to list the needed sector in next run.
    -ft <num>: call flint_set_num_threads(num) if num>1.
    -oo: the same output as official FIRE, i.e., 4/2 may appear.
    -fp <num>: set 2^fp as float precision.
    ---------------------------------------------------------------
    ```

