# Liens 

[https://wiki.visionduweb.fr/index.php/Programmation_GNU_Linux_Zenity](https://wiki.visionduweb.fr/index.php/Programmation_GNU_Linux_Zenity)

[https://doc.ubuntu-fr.org/zenity](https://doc.ubuntu-fr.org/zenity)

[https://funprojects.blog/2021/01/25/zenity-command-line-dialogs/](https://funprojects.blog/2021/01/25/zenity-command-line-dialogs/)



# Choix
`#! /bin/bash`
`selection=$(zenity --list "Option 1" "Option 2" "Option 3" --column="Choix unique :" --text="Choisir une seule option." --title="Choisir une option.")`

`case "$selection" in`
`"Option 1")zenity --info --text="Choix No1";;`
`"Option 2")zenity --info --text="Choix No2";;`
`"Option 3")zenity --info --text="Choix No3";;`
`esac`



`zenity --entry --title="Jour" --text="Veuillez indiquer le jour de la semaine" Lundi Mardi Mercredi "Autre jour..."`

# Menu cliquable

`#!/bin/bash`
`file=$(zenity --width=360 --height=320 --list --title "Menu" --text "Ouvrir un lien." --column Fichiers "Vision du web" "Lien1" "Lien2" "Lien3")`

`if [ "$file" = "Vision du web" ]; then`
   `xdg-open https://www.visionduweb.eu`

`elif [ "$file" = "Lien1" ]; then`
   `xdg-open /home/USER/Dossier/fichier.ext`

`elif [ "$file" = "Lien2" ]; then`
   `xdg-open /home/USER/Dossier/fichier.odt`

`elif [ "$file" = "Lien3" ]; then`
   `xdg-open /home/franck/`

`else`
   `exit 0`

`fi`



