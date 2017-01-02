la commande a lancer en cron:
 
***
> php /var/www/html/AGREGATSCDC/app/console import:zoho_contacts **24112016** 

***
`la date en paramètre au format dmY .`

`si la date n'est pas fournis en paramètre, le script prend la date du jours`

`le fichier importer doit être télécharger dans le répertoire suivants: /**var/www/html/AGREGATSCDC/uploads/Load**`

`exemple du nom de fichier : **Contact_Hebdo_24112016.csv** ce qui correspond a Contact_Hebdo_**dmY**.csv`