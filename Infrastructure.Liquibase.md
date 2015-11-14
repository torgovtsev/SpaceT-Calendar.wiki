**[Home](https://github.com/torgovtsev/teamcalendar/wiki/Home) > [Infrastructure](https://github.com/torgovtsev/teamcalendar/wiki/Infrastructure)**


# Create Run Configuration

* Create run_liquibase.bat file into Project root folder with following contents:

'mvn liquibase:update -Dliquibase.dropFirst=true'

* Choose "External Tools Configuration" from Run Configuration expandable area into Eclipse:

![Run configuration](http://s010.radikal.ru/i312/1511/29/35cc1cea33a0.png)

* Create new configuration to Program section:
    * Into Location choose 'run_liquibase.bat' file using "Browse File System" button.

![loquibase_run](http://s018.radikal.ru/i514/1511/80/5f1541b857a4.png)

* Click "Apply"

* Click "Run"

# Add Configuration into Favorites

* Choose "Orginize favorites" from Run Configuration expandable area into Eclipse
* Click "Add" button and choose created configuration
* Click "Ok" button