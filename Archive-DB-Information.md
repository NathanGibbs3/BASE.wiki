# Archiving Alerts

Alerts can be archived by following these steps:
1. In preparation to archive alerts, a separate database must be created.
   1. This archive database must be the same [schema version](https://github.com/NathanGibbs3/BASE/wiki/Dev.-Ref.---Snort-Versions-and-DB-schema-Versions) as the one from which alerts will be copied.
   1. Use the appropriate create_mysql/create_postgresql script from the Snort or Barnyard2 distribution.
1. In the BASE configuration file `base_conf.php`.
   1. Update the following to reference the Archive DB.
      1. `$archive_dbname`
      1. `$archive_host`
      1. `$archive_user`
      1. `$archive_password`
      1. `$archive_port`
   1. Set '$archive_exists' to 1.
1. Run the query which contains the alerts to be archived.
   1. At the bottom of the query results will be an 'Action' box.
1. From the left-most 'Action' combo-box choose an Archive action.
   1. Archive alert(s) (copy) - Copy the specified alerts into the archive DB.
   1. Archive alert(s) (move) - Copy the specified alerts into the archive DB, then delete the alerts from the alert DB.
1. The text-box following the combo-box should be left blank
1. The alerts which will be archived need to be specified.
   1. This selection is achieved by choosing one of the three 'Action' buttons.
      1. Selected: archives those alerts which have been checked (note the check boxes in the extreme left-hand column)
      1. ALL on Screen: archives all alerts currently displayed on the screen
      1. Entire Query: archives all alerts in this query/report 
---
Adapted from: https://acidlab.sourceforge.net/acid_archive_instruct.html & https://www.andrew.cmu.edu/user/rdanyliw/snort/acid_archive_instruct.html