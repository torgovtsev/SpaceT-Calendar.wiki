**[Home](https://github.com/torgovtsev/teamcalendar/wiki/Home) > [User Stories](https://github.com/torgovtsev/teamcalendar/wiki/User-stories)**

# Summary
System should support role-based authorization. Each role is associated with a set of permissions. Each permission allows to perform atomic functionality within application (for example "view users list", "create profile", "block user account").

User may have multiple roles assigned to him. Users can belong to multiple groups. Each group may be associated with multiple roles as well. User may not participate in any group. By default new user should belong to "visitors" role with very limited permissions. Application should have "administrator" role with access granted to all functionality.

Administrator can:

1. view list of all users;
2. lock/unlock access to application for user(s) (e-mail notification should be sent to corresponding user);
3. mark users as deleted (e-mail notification should be sent)
4. create new user groups
5. edit existing user groups (rename, delete) and e-mail notification should be sent to all users withing groups
6. assign/remove users to/from group (e-mail notifications)
7. create new roles
8. assign/remove permissions to/from roles
9. assign/remove roles to/from user groups (e-mail notifications to all interested parties)
10. assign/remove roles to/from user(s) (e-mail notifications to all interested parties)
Database model for this story is [here](https://github.com/torgovtsev/teamcalendar/wiki/User-Management)