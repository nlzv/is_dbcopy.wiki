Installation: load bin/z.dbcopy.xml  
into %SYS namespace what is loading partially deployed z.dbcopy class.  
ZN "%SYS" D $SYSTEM.OBJ.Load(file,"d")

Usage: sometimes there is a need to move a database from one mount point to another
but this requires a copy database as a file and switch the database from the old location to new.
With another side applications hosted on instance needs to have minimal possible downtime. 
This is the case of usage.

Algorithm: similar to dirty file copy + incremental backup.
But there is no backup file. Updated blocks are copied from an old database to a new one without
backup file usage. For the last pass system switch 10 is set to lock globals access from other processes
and WD activated in order all updated blocks written in the old database.
At this step one is reached a state old and new databases are identical
and then a database switch from old to new happens. 
After that system switch 10 is cleared and an application runs using a new database.  

Estimation of downtime double average wd phase=5+8 time.  

If you have long wdphase=4 I expect it is a windows platform and you need an upgrade 
to a mininal supported version.

simple usage:    
do ##class(z.dbcopy).copyfun(olddbdir,newdbdir,OnLineSwitch,PassTimeLimit,PassNumberLimit)  
It is wrapper for more common copy() object method behavior of which might be changed
by defining callbacks to your code.  

do ##class(z.dbcopy).dlg()  
Simple dialog in terminal to points old and new database dirs and some other settings.  

class documatic has additional info.


