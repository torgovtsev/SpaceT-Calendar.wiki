**[Home](https://github.com/torgovtsev/teamcalendar/wiki/Home) > [Infrastructure](https://github.com/torgovtsev/teamcalendar/wiki/Infrastructure)**

# Source code location
TeamCalendar Project source code tree is located here. Project Vision is located here

Clone command:

`https://github.com/torgovtsev/SpaceT-Calendar.git`

# IDE and Plugins
Base IDE for project is Eclipse IDE for Java EE Developers. Please [download](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/lunasr2) correct version for Win32 or Win64

Plugins list:

* hibernate-tools - hibernate integration for eclipse
* JBossAS Tools - JBoss AS 7x WTP server adapters for JBoss installations
* pmd - code quality control integration
* findbugs - code quality control integration
* EclEmma - code coverage plug-in

Please install all plugins using Eclipse Marketplace plugin if possible (built-in Eclipse Luna for Java EE developers). All JBoss Tools related plugins should be installed from official update site

# Database
## Initial
Project will use [HSQLDB](http://hsqldb.org/) for development.

To start database:

1. Create runMyDb.bat inside {HSQLDB_HOME}/bin folder with following contents:
 `java -cp ../lib/hsqldb.jar org.hsqldb.server.Server --database.0 file:teamcalendarDB --dbname.0 teamcalendarDB`
2. Run runMyDb.bat
3. Connection details: 
![settings](http://s017.radikal.ru/i423/1510/54/42183b7dba04.jpg)