Mobile api routes
```
Aliases:
LOGIN("login"),
PASSWORD("password"),
NEW_PASSWORD("new password"),
TOKEN("token"),
STATUS("code"),
FIRSTNAME("first name"),
LASTNAME("last name"),
PHONE("phone number"),
EMAIL("email address"),
PICTURE("picture"),
PRODUCTION("production"),
SESSIONID("session id"),
START("start"),
END("end"),
EVENTS("events"),
EVENTID("eventid"),
EVENTDESCRIPTION("description"),
EVENTPICTURE("picture"),
EVENTSTARTDATE("start date"),
EVENTENDDATE("end date"),
EVENTUSERREGISTERED("user_registered");

GENERIC_OK("001", "ok"),
REG_SUCCESS("101", "registration successful"),
REG_ERROR_LOGIN_TAKEN("301", "registration failed, login already taken"),
REG_ERROR_LOGIN("302", "registration failed, bad login"),
REG_ERROR_PASSWORD("303", "registration failed, bad password"),
AUTH_SUCCESS("201", "authentication successful"),
AUTH_ERROR_TOKEN("202", "authentication failed, bad token"),
AUTH_ERROR_CREDENTIALS("501", "authentication failed, bad credentials"),
GENERIC_KO("401", "ko"),
INTERNAL_SERVER_ERROR("666", "Random error"),
SPORT_SESSION_NO_SESSION("410", "No sport session"),
SPORT_SESSION_BAD_SESSIONID("411", "Bad session id"),
NO_AFFILIATION("412", "Not affiliated with sport center");
```