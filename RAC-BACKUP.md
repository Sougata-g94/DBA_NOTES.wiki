`
ASMCMD> ls -l
State    Type    Rebal  Name
MOUNTED  EXTERN  N      DATA/
MOUNTED  EXTERN  N      FRA/
MOUNTED  EXTERN  N      OCR1/
ASMCMD> 
ASMCMD> 
ASMCMD> cd DATA/
ASMCMD> 
ASMCMD> ls -l
Type  Redund  Striped  Time  Sys  Name
                             N    PROD/
ASMCMD> 
ASMCMD> cd PROD/
ASMCMD> ls -l
Type  Redund  Striped  Time  Sys  Name
                             Y    CONTROLFILE/
                             Y    DATAFILE/
                             Y    ONLINELOG/
                             Y    PARAMETERFILE/
                             Y    PASSWORD/
                             Y    TEMPFILE/
ASMCMD> 
ASMCMD> cd DATAFILE/
ASMCMD> ls -l
Type      Redund  Striped  Time             Sys  Name
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    SYSAUX.258.1251478595
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    SYSTEM.257.1251478559
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    UNDOTBS1.259.1251478621
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    UNDOTBS2.265.1251479067
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    USERS.260.1251478621
ASMCMD> 
ASMCMD> 
ASMCMD> ls -l
Type      Redund  Striped  Time             Sys  Name
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    SYSAUX.258.1251478595
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    SYSTEM.257.1251478559
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    UNDOTBS1.259.1251478621
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    UNDOTBS2.265.1251479067
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    USERS.260.1251478621
ASMCMD> 
ASMCMD> 
ASMCMD> cd FRA/
ASMCMD> 
ASMCMD> ls -l
Type      Redund  Striped  Time             Sys  Name
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    SYSAUX.258.1251478595
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    SYSTEM.257.1251478559
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    UNDOTBS1.259.1251478621
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    UNDOTBS2.265.1251479067
DATAFILE  UNPROT  COARSE   DEC 24 17:00:00  Y    USERS.260.1251478621
ASMCMD> 
ASMCMD> cd ..
ASMCMD> cd ..
ASMCMD> 
ASMCMD> pwd
+DATA
ASMCMD> cd ..
ASMCMD> 
ASMCMD> pwd
+
ASMCMD> 
ASMCMD> ls -l
State    Type    Rebal  Name
MOUNTED  EXTERN  N      DATA/
MOUNTED  EXTERN  N      FRA/
MOUNTED  EXTERN  N      OCR1/
ASMCMD> 
ASMCMD> cd FRA/
ASMCMD> 
ASMCMD> ls -l
Type  Redund  Striped  Time  Sys  Name
                             Y    PROD/
ASMCMD> 
ASMCMD> cd PROD/
ASMCMD> 
ASMCMD> ls -l
Type  Redund  Striped  Time  Sys  Name
                             Y    ARCHIVELOG/
                             Y    AUTOBACKUP/
                             Y    BACKUPSET/
                             Y    CONTROLFILE/
                             Y    ONLINELOG/
ASMCMD> 
ASMCMD> cd AUTOBACKUP/
ASMCMD> ls -l
Type  Redund  Striped  Time  Sys  Name
                             Y    2026_12_08/
                             Y    2026_12_24/
ASMCMD> 
ASMCMD> cd 2026_12_24/
ASMCMD> 
ASMCMD> ls -l
Type        Redund  Striped  Time             Sys  Name
AUTOBACKUP  UNPROT  COARSE   DEC 24 17:00:00  Y    s_1252862349.296.1252862351
ASMCMD> 
ASMCMD> cd ../..
ASMCMD> pwd
+FRA/PROD
ASMCMD> 
ASMCMD> cd ..
ASMCMD> 
ASMCMD> ls -l
Type  Redund  Striped  Time  Sys  Name
                             Y    PROD/
ASMCMD> 
ASMCMD> cd PROD/
ASMCMD> 
ASMCMD> ls -l
Type  Redund  Striped  Time  Sys  Name
                             Y    ARCHIVELOG/
                             Y    AUTOBACKUP/
                             Y    BACKUPSET/
                             Y    CONTROLFILE/
                             Y    ONLINELOG/
ASMCMD> 
ASMCMD> cd BACKUPSET/
ASMCMD> 
ASMCMD> ls -l
Type  Redund  Striped  Time  Sys  Name
                             Y    2026_12_24/
ASMCMD> 
ASMCMD> cd 2026_12_24/
ASMCMD> 
ASMCMD> ls -l
Type       Redund  Striped  Time             Sys  Name
BACKUPSET  UNPROT  COARSE   DEC 24 17:00:00  Y    annnf0_TAG20261224T171830_0.292.1252862313
BACKUPSET  UNPROT  COARSE   DEC 24 17:00:00  Y    annnf0_TAG20261224T171907_0.295.1252862347
BACKUPSET  UNPROT  COARSE   DEC 24 17:00:00  Y    nnndf0_TAG20261224T171840_0.293.1252862321
ASMCMD> 

ASMCMD> ASMCMD> 
ASMCMD> exit
[grid@rac1 bin]$ 
[grid@rac1 bin]$ 
[grid@rac1 bin]$ 
[grid@rac1 bin]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Dec 24 17:24:54 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (not mounted)

RMAN> list backup;

using target database control file instead of recovery catalog
RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-03002: failure of list command at 12/24/2026 17:25:56
ORA-01507: database not mounted

RMAN> exit


Recovery Manager complete.
[grid@rac1 bin]$ 
[grid@rac1 bin]$ 
[grid@rac1 bin]$ su oracle
Password: 
[oracle@rac1 bin]$ 
[oracle@rac1 bin]$ 
[oracle@rac1 bin]$ 
[oracle@rac1 bin]$ 
[oracle@rac1 bin]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Thu Dec 24 17:27:38 2026
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=663317036)

RMAN> list backup summary;

using target database control file instead of recovery catalog

List of Backups
===============
Key     TY LV S Device Type Completion Time #Pieces #Copies Compressed Tag
------- -- -- - ----------- --------------- ------- ------- ---------- ---
1       B  F  A DISK        08-DEC-26       1       1       NO         TAG20261208T172020
2       B  A  A DISK        24-DEC-26       1       1       NO         TAG20261224T171830
3       B  F  A DISK        24-DEC-26       1       1       NO         TAG20261224T171840
4       B  A  A DISK        24-DEC-26       1       1       NO         TAG20261224T171907
5       B  F  A DISK        24-DEC-26       1       1       NO         TAG20261224T171909

RMAN> list backup;


List of Backup Sets
===================


BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
1       Full    18.89M     DISK        00:00:03     08-DEC-26      
        BP Key: 1   Status: AVAILABLE  Compressed: NO  Tag: TAG20261208T172020
        Piece Name: +FRA/PROD/AUTOBACKUP/2026_12_08/s_1251480020.262.1251480023
  SPFILE Included: Modification time: 08-DEC-26
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2044846      Ckp time: 08-DEC-26

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
2       394.92M    DISK        00:00:07     24-DEC-26      
        BP Key: 2   Status: AVAILABLE  Compressed: NO  Tag: TAG20261224T171830
        Piece Name: +FRA/PROD/BACKUPSET/2026_12_24/annnf0_tag20261224t171830_0.292.1252862313

  List of Archived Logs in backup set 2
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2014776    08-DEC-26 2048991    08-DEC-26
  1    6       2049117    13-DEC-26 2049243    13-DEC-26
  1    7       2049243    13-DEC-26 2084862    13-DEC-26
  1    8       2084878    13-DEC-26 2084903    13-DEC-26
  1    9       2084903    13-DEC-26 2097927    13-DEC-26
  1    10      2097939    19-DEC-26 2098040    19-DEC-26
  1    11      2098040    19-DEC-26 2243085    19-DEC-26
  1    12      2243085    19-DEC-26 2354724    19-DEC-26
  1    13      2354724    19-DEC-26 2481827    24-DEC-26
  1    14      2481827    24-DEC-26 2481831    24-DEC-26
  1    15      2481831    24-DEC-26 2481833    24-DEC-26
  1    16      2481833    24-DEC-26 2481917    24-DEC-26
  2    1       2031557    08-DEC-26 2031626    08-DEC-26
  2    2       2041360    08-DEC-26 2049119    13-DEC-26
  2    3       2049119    13-DEC-26 2049121    13-DEC-26
  2    4       2049121    13-DEC-26 2049217    13-DEC-26
  2    5       2051143    13-DEC-26 2084880    13-DEC-26
  2    6       2084880    13-DEC-26 2084882    13-DEC-26
  2    7       2084882    13-DEC-26 2084888    13-DEC-26
  2    8       2085012    13-DEC-26 2091200    13-DEC-26
  2    9       2091356    13-DEC-26 2097941    19-DEC-26
  2    10      2097941    19-DEC-26 2097943    19-DEC-26
  2    11      2097943    19-DEC-26 2098009    19-DEC-26
  2    12      2122761    19-DEC-26 2243084    19-DEC-26
  2    13      2243084    19-DEC-26 2243091    19-DEC-26
  2    14      2244240    19-DEC-26 2354723    19-DEC-26
  2    15      2354723    19-DEC-26 2354729    19-DEC-26
  2    16      2355780    19-DEC-26 2360404    20-DEC-26
  2    17      2481828    24-DEC-26 2481920    24-DEC-26
  2    18      2481920    24-DEC-26 2482902    24-DEC-26

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
3       Full    1.19G      DISK        00:00:16     24-DEC-26      
        BP Key: 3   Status: AVAILABLE  Compressed: NO  Tag: TAG20261224T171840
        Piece Name: +FRA/PROD/BACKUPSET/2026_12_24/nnndf0_tag20261224t171840_0.293.1252862321
  List of Datafiles in backup set 3
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 2482927    24-DEC-26              NO    +DATA/PROD/DATAFILE/system.257.1251478559
  3       Full 2482927    24-DEC-26              NO    +DATA/PROD/DATAFILE/sysaux.258.1251478595
  4       Full 2482927    24-DEC-26              NO    +DATA/PROD/DATAFILE/undotbs1.259.1251478621
  5       Full 2482927    24-DEC-26              NO    +DATA/PROD/DATAFILE/undotbs2.265.1251479067
  7       Full 2482927    24-DEC-26              NO    +DATA/PROD/DATAFILE/users.260.1251478621

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
4       6.50K      DISK        00:00:01     24-DEC-26      
        BP Key: 4   Status: AVAILABLE  Compressed: NO  Tag: TAG20261224T171907
        Piece Name: +FRA/PROD/BACKUPSET/2026_12_24/annnf0_tag20261224t171907_0.295.1252862347

  List of Archived Logs in backup set 4
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  2    19      2482902    24-DEC-26 2482944    24-DEC-26

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
5       Full    18.92M     DISK        00:00:01     24-DEC-26      
        BP Key: 5   Status: AVAILABLE  Compressed: NO  Tag: TAG20261224T171909
        Piece Name: +FRA/PROD/AUTOBACKUP/2026_12_24/s_1252862349.296.1252862351
  SPFILE Included: Modification time: 24-DEC-26
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 2482957      Ckp time: 24-DEC-26

RMAN> 

RMAN> 

RMAN> validate database;    

Starting validate at 24-DEC-26
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=47 instance=prod1 device type=DISK
channel ORA_DISK_1: starting validation of datafile
channel ORA_DISK_1: specifying datafile(s) for validation
input datafile file number=00001 name=+DATA/PROD/DATAFILE/system.257.1251478559
input datafile file number=00003 name=+DATA/PROD/DATAFILE/sysaux.258.1251478595
input datafile file number=00004 name=+DATA/PROD/DATAFILE/undotbs1.259.1251478621
input datafile file number=00005 name=+DATA/PROD/DATAFILE/undotbs2.265.1251479067
input datafile file number=00007 name=+DATA/PROD/DATAFILE/users.260.1251478621
channel ORA_DISK_1: validation complete, elapsed time: 00:00:07
List of Datafiles
=================
File Status Marked Corrupt Empty Blocks Blocks Examined High SCN
---- ------ -------------- ------------ --------------- ----------
1    OK     0              17124        116490          2584059   
  File Name: +DATA/PROD/DATAFILE/system.257.1251478559
  Block Type Blocks Failing Blocks Processed
  ---------- -------------- ----------------
  Data       0              81143           
  Index      0              13123           
  Other      0              5090            

File Status Marked Corrupt Empty Blocks Blocks Examined High SCN
---- ------ -------------- ------------ --------------- ----------
3    OK     0              21139        72960           2584138   
  File Name: +DATA/PROD/DATAFILE/sysaux.258.1251478595
  Block Type Blocks Failing Blocks Processed
  ---------- -------------- ----------------
  Data       0              7489            
  Index      0              4116            
  Other      0              40216           

File Status Marked Corrupt Empty Blocks Blocks Examined High SCN
---- ------ -------------- ------------ --------------- ----------
4    OK     0              1            44800           2584138   
  File Name: +DATA/PROD/DATAFILE/undotbs1.259.1251478621
  Block Type Blocks Failing Blocks Processed
  ---------- -------------- ----------------
  Data       0              0               
  Index      0              0               
  Other      0              44799           

File Status Marked Corrupt Empty Blocks Blocks Examined High SCN
---- ------ -------------- ------------ --------------- ----------
5    OK     0              2181         3200            2483061   
  File Name: +DATA/PROD/DATAFILE/undotbs2.265.1251479067
  Block Type Blocks Failing Blocks Processed
  ---------- -------------- ----------------
  Data       0              0               
  Index      0              0               
  Other      0              1019            

File Status Marked Corrupt Empty Blocks Blocks Examined High SCN
---- ------ -------------- ------------ --------------- ----------
7    OK     0              93           641             2138082   
  File Name: +DATA/PROD/DATAFILE/users.260.1251478621
  Block Type Blocks Failing Blocks Processed
  ---------- -------------- ----------------
  Data       0              65              
  Index      0              15              
  Other      0              467             

channel ORA_DISK_1: starting validation of datafile
channel ORA_DISK_1: specifying datafile(s) for validation
including current control file for validation
including current SPFILE in backup set
channel ORA_DISK_1: validation complete, elapsed time: 00:00:01
List of Control File and SPFILE
===============================
File Type    Status Blocks Failing Blocks Examined
------------ ------ -------------- ---------------
SPFILE       OK     0              2               
Control File OK     0              1204            
Finished validate at 24-DEC-26

RMAN> 

RMAN> restore database validate;

Starting restore at 24-DEC-26
using channel ORA_DISK_1

channel ORA_DISK_1: starting validation of datafile backup set
channel ORA_DISK_1: reading from backup piece +FRA/PROD/BACKUPSET/2026_12_24/nnndf0_tag20261224t171840_0.293.1252862321
channel ORA_DISK_1: piece handle=+FRA/PROD/BACKUPSET/2026_12_24/nnndf0_tag20261224t171840_0.293.1252862321 tag=TAG20261224T171840
channel ORA_DISK_1: restored backup piece 1
channel ORA_DISK_1: validation complete, elapsed time: 00:00:08
Finished restore at 24-DEC-26

RMAN> 

RMAN>               

RMAN> 

RMAN> delete backup completed after 'trunc(SYSDATE)';  

using channel ORA_DISK_1

List of Backup Pieces
BP Key  BS Key  Pc# Cp# Status      Device Type Piece Name
------- ------- --- --- ----------- ----------- ----------
2       2       1   1   AVAILABLE   DISK        +FRA/PROD/BACKUPSET/2026_12_24/annnf0_tag20261224t171830_0.292.1252862313
3       3       1   1   AVAILABLE   DISK        +FRA/PROD/BACKUPSET/2026_12_24/nnndf0_tag20261224t171840_0.293.1252862321
4       4       1   1   AVAILABLE   DISK        +FRA/PROD/BACKUPSET/2026_12_24/annnf0_tag20261224t171907_0.295.1252862347
5       5       1   1   AVAILABLE   DISK        +FRA/PROD/AUTOBACKUP/2026_12_24/s_1252862349.296.1252862351

Do you really want to delete the above objects (enter YES or NO)? yes
deleted backup piece
backup piece handle=+FRA/PROD/BACKUPSET/2026_12_24/annnf0_tag20261224t171830_0.292.1252862313 RECID=2 STAMP=1252862312
deleted backup piece
backup piece handle=+FRA/PROD/BACKUPSET/2026_12_24/nnndf0_tag20261224t171840_0.293.1252862321 RECID=3 STAMP=1252862321
deleted backup piece
backup piece handle=+FRA/PROD/BACKUPSET/2026_12_24/annnf0_tag20261224t171907_0.295.1252862347 RECID=4 STAMP=1252862347
deleted backup piece
backup piece handle=+FRA/PROD/AUTOBACKUP/2026_12_24/s_1252862349.296.1252862351 RECID=5 STAMP=1252862350
Deleted 4 objects


RMAN> 

RMAN> list backup summary;


List of Backups
===============
Key     TY LV S Device Type Completion Time #Pieces #Copies Compressed Tag
------- -- -- - ----------- --------------- ------- ------- ---------- ---
1       B  F  A DISK        08-DEC-26       1       1       NO         TAG20261208T172020

RMAN> 

RMAN> 

RMAN> restore database validate;

Starting restore at 24-DEC-26
using channel ORA_DISK_1

datafile 5 will be created automatically during restore operation
RMAN-00571: ===========================================================
RMAN-00569: =============== ERROR MESSAGE STACK FOLLOWS ===============
RMAN-00571: ===========================================================
RMAN-03002: failure of restore command at 12/24/2026 17:40:06
RMAN-06026: some targets not found - aborting restore
RMAN-06023: no backup or copy of datafile 7 found to restore
RMAN-06023: no backup or copy of datafile 4 found to restore
RMAN-06023: no backup or copy of datafile 3 found to restore
RMAN-06023: no backup or copy of datafile 1 found to restore

RMAN> 




`