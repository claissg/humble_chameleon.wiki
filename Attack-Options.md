### Admin Interfaces
By default, Humble Chameleon has three admin interfaces that can be accessed by adding 'config', 'access', or 'credz' to any portion of the URL. To view these interfaces, you need a special admin cookie set in your browser. This cookie is defined in the admin_config.json in the project's root directory. You can set the admin cookie by visiting a special URL that is also defined in the admin_config.json. For example, if you are phishing with 'phishy.com', and have not changed Humble Chameleon's default admin_config.json, then visiting the following URL would set the admin cookie:
```
https://www.phishy.com/longurlsearchstring
```
Once used, this URL will stop working. If you need to issue the admin cookie to other devices, to invite others to your campaign or check logs from your phone, then you can manually set the 'set_admin' 'switch' back to 'true' in the admin_config.json and restart the Humble Chameleon server. This design allows you to share access to Humble Chameleon without the need to give full access to your server.

NOTE: While the admin_cookie is set, Humble Chameleon ignores cookies for the admin device. This keeps the logs more clean but can effect testing. Use a separate, 'victim' device for testing session captures.

### Access page
Add 'access' to any portion of the URL in order to view the access logs for your Humble Chameleon server. This is designed to mirror the real-time console output of the tool.

### Credz page
Add 'credz' to any portion of the URL to access the credentials log. This is where you can view and search session cookies and POST data entered into your phishing domains. You can also use buttons to steal session cookies or replay POST data with a single click.

NOTE: If you use the 'Steal It!' or 'Replay It!' buttons, then make sure you are visiting your credz page from the same phishing domain and subdomain that those sessions or POST data were harvested from. Otherwise, you will be authenticating or posting to the wrong location.

### Config page
Add 'config' to any portion of the URL to access the configuration page. Here, you can edit config.json, from the browser, on the fly. You can use the 'Add Domain' button to add a config template for a new phishing domain. After making changes to the config, you can use the 'Validate JSON' button to ensure you didn't commit any syntax errors that would break the server. If there is an error, the Validate JSON function will attempt to give you a clue as to where the issue occurred. Phishing domains can be configured with the following options:

#### Domain:
This is 'phishing_domain.com' in the template. You should swap this out for your phishing domain. Do not include a subdomain here. Subdomains are determined by each web request.

#### primary_target:
This is the domain that you will hide your phishing activities. You should chose a domain that does not have any malicious content on it. Scanners and web crawlers will be presented content from this domain. Ideally, we can set up the primary target weeks before the attack and attempt the get the domain categorized.
#### secondary_target:
This is the domain that you want to target during the phishing attack.
#### replacements:
This is an optional set of key:value pairs that allows you to make additional string replacements on all text content returned by the target server. For instance, some web services interact with multiple domains as part of the login process. In these cases, we can replace every reference to the second domain involved in the login process with references to another Humble Chameleon domain. We can then set up the second Humble Chameleon domain to field queries for the second login domain.
#### custom_headers:
This is an optional set of key:value pairs that allows you to set your own custom HTTP headers on all response returned from the phishing domain. Useful for setting headers like "Access-Control-Allow-Origin" if need be.
#### snitch:
The snitch is a search string that allows us to stop performing the man-in-the-middle attack in order to prevent users from killing the sessions we've gathered. You should set the 'redirect_url' to the legitimate login URL of the service you are attacking. This will give the user the impression that they have logged off of the service, when in reality, they have simply been redirected to a domain that they never logged into. For example, if we know that the browser sends a POST request to '/account/Logoff.php', then we can set the 'snitch_string' to something like 'Logoff'.
#### url_search:
This is a string that lets Humble Chameleon know that the request has come from from a phishing victim. A simple example would be to set the 'search_string' to the subdomain that you want to attack. However, this could result in the domain being burned by automated scanners that are looking for phishing sites. A better option is to set the 'search_string' to either a portion of the login URL for the service we are targeting, or a custom GET parameter that is added to each phishing link:

'search_string':'auth/logon'
```
https://webmail.phishy.com/owa/auth/logon.aspx
```
'search_string':'custom_param'
```
https://webmail.phishy.com/owa/auth/logon.aspx?custom_param
```
In both cases, Humble Chameleon can only detect the correct target for the first HTTP request. Therefore, we need to tag the victim's browser by using an 'evil_cookie'. In the 'url_search' section, set the 'set_cookie' switch to true.
#### cookie_search:
This is a custom cookie that we can set to tag the browsers of phishing victims. After setting this cookie, the victim's browser will present it to our server along with all further requests. In this way, we can detect the correct target for these requests. The evil_cookie (and admin_cookie BTW) is stripped from all requests before forwarding on to the target server. This ensures that all traffic from our server to the target web server looks like legitimate web traffic.
### TODO
Add other triggers besides url_search. IP whitelisting and user agent search may be useful.

Add a wwwroot option to serve payloads directly from Humble Chameleon server.

Add script injection option to aid in payload injection alongside legitimate content.