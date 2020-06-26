# Installer la licence (AJ_Tools_xliff_setLicense)

Afin d'installer votre licence, vous devez exécuter la méthode "AJ_Tools_xliff_setLicense" avec la licence fournit.

````4d
  AJ_Tools_xliff_setTables (ds.language;ds.file;ds.group;ds.string)
  AJ_Tools_xliff_setLicense ("1DXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX")
````

Vous devez aussi installer la licence sur la méthode base "Sur démarrage serveur" si vous souhaitez utiliser le composant en client/serveur.

# Démo Mode

Si vous n'avez pas de licence valide, vous pouvez toujours lancer l'éditeur XLIFF en "Mode Démo".

Lorsque vous utilisez le mode démo, vous pouvez importer vos fichiers XLIFF existants (ou créer de nouvelles chaînes à partir de zéro) et jouer un peu avec l'éditeur XLIFF.

Vous ne pourrez pas avoir plus de 4 fichiers, 10 groupes par fichier et 10 chaînes par groupe. 

Vous ne pourrez pas exporter vos fichiers XLIFF.