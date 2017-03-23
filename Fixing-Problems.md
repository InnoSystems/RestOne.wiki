
### Klasse Applikation.java läßt sich nicht starten
Folgende Fehlermeldung wird in der Console angezeigt:

`Cannot determine embedded database driver class for database type NONE. If you want an embedded database please put a supported one on the classpath. If you have database settings to be loaded from a particular profile you may need to active it (no profiles are currently active).`

**Lösung:**
Persistenz in POM.xml mit Version konkretisieren

`<groupId>com.h2database</groupId>`

`<artifactId>h2</artifactId>`

`<version>1.4.190</version>`
