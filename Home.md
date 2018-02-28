YOURLS forked by emanfantastic 20180228.

***
Goals for this fork:
1. Expand database support
2. Add enterprise level AAA

* Intended to be agnostic, accessible and safe:
  - Code confined to areas served by the web server
  - All settings configured via web interface, fully available upon install (no server config)
  - No direct interaction with the server environment or file system (host immune if code compromised)
  - Requires no web server configuration
  - Requires no operating system configuration

Details:
PostgreSQL support was the initial idea and getting that could be done in a specific manner. However, implementing PDO allows for all databases supported by PDO to be used.

Using LDAP for authentication will make it easier for a provider agnostic strategy handled purely in PHP.  Other options introduce the need to add software and/or alter web browser and operating system settings.

