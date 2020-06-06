# PRs
Realizar PRs chicos para poder mergear lo antes posible a master.
Los PRs tienen que estar relacionados al issue que resuelven.
Avisar al equipo cuando haya un PR nuevo para revisarlo lo antes posible.
Para los PR de features, agregar a Ari y Martin como reviewers.
Para los PR "menores" basta con la aprobación de algún integrante para mergear.

# Commits
Convencion adoptada:
* **feature:** //mensaje
* **fix:** //mensaje
* **refactor:** //mensaje
* **feat:** //mensaje
* **docs:** //mensaje
* **style:** //mensaje

# Acceso a Firebase:
* Usuario: myprivateblog.grupo3@gmail.com
* pass: pdsgrupo3

# Reglas Firestore:
Para modificar las reglas de Firestore se debe modificar el archivo _database.rule.json_.
Para actualizarlo en Firebase se debe tener Firebase Cli instalado y se debe loguear mediante el comando
`firebase login`
Una vez logueado deployar las modificaciones con el comando `firebase deploy --only firestore:rules`

