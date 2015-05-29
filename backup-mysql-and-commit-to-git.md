```

#!/bin/bash
# Purpose: Backup mysql
# Author: Vivek Gite; under GNU GPL v2.0+
NOW=$(date +"%Y-%m-%d")
DEST="/data/backup/DOP/db/${NOW}"
# set mysql login info
MUSER="dbbackup"                # Username
MPASS='dbbackup'   # Password
MHOST="127.0.0.1"  # Server Name

# guess binary names
MYSQL="$(which mysql)"
MYSQLDUMP="$(which mysqldump)"
GZIP="$(which gzip)"

[ ! -d "${DEST}" ] && mkdir -p "${DEST}"

cd $DEST

# get all db names
DBS="$($MYSQL -u $MUSER -h $MHOST -p$MPASS -Bse 'show databases')"
for db in $DBS
do
 FILE="mysql-${db}.${NOW}-$(date +"%T").gz"
 # get around error
 $MYSQLDUMP --single-transaction -u $MUSER -h $MHOST -p$MPASS -P 33061 $db | $GZIP -9 > $FILE

 git add $FILE

done

git commit -m "${NOW}"
git push origin master

```
