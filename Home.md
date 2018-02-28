YOURLS forked by emanfantastic 20180228.

***
Goals for this fork:
1. Expand database support
2. Add enterprise level AAA

Guiding principles:
* Agnostic, web-space:
  - Confine to areas served by the web server
  - Web interface for configuration
  - No direct interaction with server environment or file system
  - Requires no web server configuration
  - Requires no operating system configuration

Details:
PostgreSQL support was the initial idea.  
Getting PostgreSQL support could be done in a specific manner but implementing PDO instead would allow for any RDBMS supported by PDO to be used.

Alternatives to using LDAP for authentication and access control against Active Directory exist. However, using LDAP will make it easier to code for a provider agnostic implementation and handled purely in PHP.