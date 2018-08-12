### Basic Usage
After installing Humble Chameleon and adding a phishing domain, you can use screen or tmux to keep the server running:
```
cd tools/humble_chameleon
tmux
node index.js
```
Use the 'config' admin interface to set primary and secondary targets, set up a url_search for your phishing links and optionally use/customize an evil_cookie. You can then send out phishing links with the url_search included in the URL and wait for your cookies and POST data to come in. Use the 'credz' admin interface to use any captured credentials or session cookies.

### Search It
From the 'credz' admin interface, you can search for strings in the captured cookies and POST data. If you hit 'search' without any query data, it will clear the search filter.

### Steal It!
You can use the 'Steal It!' button next to captured auth cookies in order to inject them into the current browsing session. You can then reload the root page (of your phishing domain) to log into the target service as the victim (through your phishing domain). This only works if you make sure to visit the 'credz' interface from the same domain/subdomain as the phishing domain that was used to capture the credentials. Humble Chameleon logs all unique cookies from victims by default and therefore may capture cookies that do not contain an auth token. A little trial and error may be needed. Once you figure out which cookie is the auth token, you can use the search functionality to narrow things down.

### Replay It!
Clicking this button will trigger some JavaScript to replay the captured POST data to the URL that it was captured from as if it were an HTML form. Again, to use this button, you must be viewing the 'credz' interface from the same phishing domain/subdomain that the POST data was collected from.

### Logs
A text version of the 'access', 'credz', and 'error' logs is stored in the 'logs' directory off of the project root. You can use these logs to grep for credentials or other information from the command line. There is also a 'clear_logs' bash script to delete all logs and remove the database. Restart the Humble Chameleon server to create a new database.