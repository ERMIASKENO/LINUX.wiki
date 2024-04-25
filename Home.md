Welcome to the LINUX wiki!
BACK UP LINX SERVER
1.THIS how we move file from source server to destination server
# we have to ssh to source and destination server with super user to perform backup operation
-ssh root@sourceserver
go to location where backup file is located
-cd /var/www/backupsource/
ls -l
-
-
-
to archvive backup file on source server use the below script
#tar -zcf backupsource.tar.gz -C /vr/www/backupsource
ls
backupsource.tar.gz= this include files inside /vr/www/backupsource 
# to extract archive file
-tar -xzvf backupsource.tar.gz
-
-
-
-
to remove archive file
#rm -rf *
-to excute the script repeatedly and generate unique name each time
#tar -zcf backupsource$(date +%y%m%d).tar.gz -C /vr/www/backupsource = this will generate backup with specif date number as tag
-for good file management it good to create backup directory as per time for instance 
mkdir daily = story daily backup here
mkdir weekly = store weekly backup here
mkdir monthly = store monthly backup here
 to direct backup file to go in specific directory we follwo the below command
-tar -zcf ~backups/daily/backupsource$(date +%y%m%d).tar.gz -C /vr/www/backupsource
-tar -zcf ~backups/weekly/backupsource$(date +%y%m%d).tar.gz -C /vr/www/backupsource
-tar -zcf ~backups/monthly/backupsource$(date +%y%m%d).tar.gz -C /vr/www/backupsource

* we can use find command to find older version of file from specific directory and delete
-find ~backup/daily* -mtime +7 -delete =this script will find file in backup daily directory which is older than 7 days and delete
 *****we back up the file with below comand
-rsync -a --delete /root/backups/ root@destinationserver




-ssh root@destination server
