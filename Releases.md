# v. 1.1.005 (05/06/2020)
- added welcome page graphic
- 'order by id' added to SQL queries
- refactored _footer.gsp
# v. 1.1.004 (05/01/2020)
- major release
- functionality to create Questions
- functionality to create Question File
- functionality to add tooltips to screens
- html pages for many areas
- "Start Game" screen has search function to find QF for game.
# v 1.0.004
- added roles html page
- tweaks to other pages
- added gotcha html page
# v. 1.0.001 (03/31/2020)
Cosmetic changes
* new colors and logo
# v. 0.9.102
UI functional and cosmetic changes
* workaround for lack of ROLE_USER not working, so after registration
  the user is logged out and must log in again (spring security
  behavior).
* failed login gives error message suggesting check case of username
  and password.
* register screen has themed layout.
* min password length = 6
  max password length = 32
* incomplete pages now say "Under construction."

# v. 0.9.101
* Force use of HTTPS.  Grails Spring Security plugin configured to send redirects such that all traffic occurs over HTTPS connection.  Tomcat configuration also changed (necessary?).

* Start game wizard (jquery Steps and Boot grid plugin) recognizes a click on the check box icon.

* Pagination widget on Saved games page now working.

* Fuller explanation of game types (PR/OLR/CR) given on first step.

* Game list shows PR/OLR/CR instead of 0/1/2.  Game details shows Presentation Round, Open Lightning Round, Countdown Round.
