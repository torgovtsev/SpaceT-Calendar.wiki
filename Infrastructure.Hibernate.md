**[Home](https://github.com/torgovtsev/teamcalendar/wiki/Home) > [Infrastructure](https://github.com/torgovtsev/teamcalendar/wiki/Infrastructure)**


# Auto-generation entities

* Open perspective: Hibernate

* Configure "Hibernate configuration" like on the picture:

![hibernate configuration](http://s020.radikal.ru/i702/1511/4b/5a96b94a1018.png)

* Open Hibernate Code Generation Configuration (Choose into expandable area for hibernate Run):

![HCGC](http://s019.radikal.ru/i616/1511/05/401ff18921bf.png)

* Create new configuratin with same parameters:

![Run configuration](http://s009.radikal.ru/i308/1511/03/de389f4d3aa8.png)

* Choose on Exporters inset:
    * User Java 5 syntax
    * Generate EJB3 annotations
    * Domain code (.java)

* Click "Apply"

* Click "Run"