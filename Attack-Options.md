### Admin Interfaces
By default, Humble Chameleon has three admin interfaces that can be accessed by adding 'config', 'access', or 'credz' to any portion of the URL. To view these interfaces, you need a special admin cookie set in your browser. This cookie is defined in the admin_config.json in the project's root directory. You can set the admin cookie by visiting a special URL that is also defined in the admin_config.json. For example, if you are phishing with 'phishy.com', and have not changed Humble Chameleon's default admin_config.json, then visiting the following URL would set the admin cookie:
```
https://www.phishy.com/longurlsearchstring
```
Once used, this URL will stop working. If you need to issue the admin cookie to other devices, to invite others to your campaign or check logs from your phone, then you can manually set the 'set_admin' 'switch' back to 'true' in the admin_config.json and restart the Humble Chameleon server. This design allows you to share access to Humble Chameleon without the need to give full access to your server.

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
#### secondary_target:
#### replacements:
#### custom_headers:
#### snitch:
#### url_search:
#### cookie_search: