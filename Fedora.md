Strg + D → Lesezeichen in der Sitebar anlegen

Immer Text Adresszeile aktivieren
gsettings set org.gnome.nautilus.preferences always-use-location-entry true 

Backspace aktivieren

Spezielle Tasten in nautilus aktivieren: 
Datei ~/home/think/.congig/nautilus/accels

Backspace → (gtk_accel_path "<Actions>/ShellActions/Back" "BackSpace")
Entf → (gtk_accel_path "<Actions>/DirViewActions/Trash" "Delete")