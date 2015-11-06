**[Home](https://github.com/torgovtsev/teamcalendar/wiki/Home) > [Implementation](https://github.com/torgovtsev/teamcalendar/wiki/Implementation) > [Data Layer](https://github.com/torgovtsev/teamcalendar/wiki/Data-Layer)**

# Introduction

Database model for user registration user story:

![user registration](http://i079.radikal.ru/1311/51/954abc3f076d.png)

Validation iformation (generated) is stored in separate db table. This information is generated when new user submits registration information for first time. Every record has expiration period (valid_to atribute)