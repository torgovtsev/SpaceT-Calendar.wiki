**[Home](https://github.com/torgovtsev/teamcalendar/wiki/Home) > [User Stories](https://github.com/torgovtsev/teamcalendar/wiki/User-stories)**

# Summary
There should exist a way of registering new users within the application. User should provide following information during registration (all required fields are marked with bold):

1. **First name**
2. **Last name**
3. **E-mail**
4. **Password**
5. **Secret question**
6. **Secret answer**
7. Unique mobile phone number
8. Sex
9. **Age**
10. Country (dropdown)

E-mail is uniquie and registration functionality should verify that e-mail is free (no more users with the same e-mail already present in system) "on-fly" (see example [here](https://passport.yandex.ru/passport?mode=simplereg&require_hint=1&retpath=https%3A%2F%2Fmail.yandex.ru%2F%3Forigin%3Dhome_ru_l&origin=home_ru_l) and try to type something into "Login" input field to see the idea)

Password should be typed in secure way (hidden with asterics or dots). There should be also secure password confitmation input field. Password should be hashed before storing it in database (or other persistent storage).

User should also type in secret question. Answer to this questions should be typed in secure way (like password and password confirmation). Secret question and answer are used for password restore functionality inside separate [user-story](https://github.com/torgovtsev/teamcalendar/wiki/User-Stories.Restore-password). Answer to secret question should be hashed (no plain-text storage for it).

![act User registraion](http://s001.radikal.ru/i194/1311/83/cd7f9e022703.png)

System should store registration date. System should verify user validity using e-mail confirmation. When user fills all required fields and submit result to server then system should generate unique identifier and send it to the user using e-mail provided during registration. This unique identifier should be valid for some time period (for example 2 hours). User can either navigate to application and confirm registration using web-link from generated e-mail or he can access special "confirmation" page and enter identifier manually withing this page.

If confirmation is successful then account should be marked and "valid" or "verified" and user can log in (authenticate). If user fail to confirm his registration using 3 attempts then registration record should be removed from system and registration process shoul be performed once again. After every invalid confirmation attempt e-mail notification should be sent to user (with remaining attempts count). In case of successful confirmation "welcome" e-mail should be sent to user.
![act User activation](http://s45.radikal.ru/i109/1311/57/42113be1a686.png)
Database model can be find [here](https://github.com/torgovtsev/teamcalendar/wiki/User-Registration)