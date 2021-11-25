
# Choix
`#! /bin/bash`
`selection=$(zenity --list "Option 1" "Option 2" "Option 3" --column="Choix unique :" --text="Choisir une seule option." --title="Choisir une option.")`

`case "$selection" in`
`"Option 1")zenity --info --text="Choix No1";;`
`"Option 2")zenity --info --text="Choix No2";;`
`"Option 3")zenity --info --text="Choix No3";;`
`esac`



`zenity --entry --title="Jour" --text="Veuillez indiquer le jour de la semaine" Lundi Mardi Mercredi "Autre jour..."`


