The number of participants to show in Latest and Ranked can be set in the file database.php

The parameters to connect to the database can be set in database.php

To webpage to show the lateste runs: <url>/latest.html
To show the webpage with  ranked runs, the class can be selected with a query string appended to the URL:
<url>/ranked.html?class=<class>
for example http://<IP>/ranked.html?class=T1

Ranked.html displays up to 16 drivers per page at 1920x1080. Set $showranked
in database.php to the total number of drivers to fetch across all pages
(for example, 35 for a class with 35 drivers). The default limit is 10.
Use Ranked.html?class=T1&page=2 for positions 17-32, or page=3 for 33-48.
The first page is shown by default. Pages past the end show the last page.
Time differences on every page refer to the class leader.
