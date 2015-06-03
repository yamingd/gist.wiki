```
#!/bin/bash

TARGET="$1"
NAME="$2"

echo $TARGET
echo $NAME

cd $TARGET

fname="${NAME}_$(date +'%H%M%S').tar.gz"
folder="/data/backup/X-DOP/deploy/$(date +'%Y-%m-%d')"

echo "fname:${fname}"

tar --gzip -cf $fname webapps/ROOT
mkdir -p $folder
mv $fname $folder
cd $folder

git add $fname
git commit -m $fname
git push origin master
```
