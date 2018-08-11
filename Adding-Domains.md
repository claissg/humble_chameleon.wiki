# Adding Domains

### Set up  DNS
Purchase your phishing domain from your favorite registrar and go to your DNS settings. Then add two 'A' records for '@' and '*' and point them to the IP address of your Humble Chameleon server. The purpose of these records is to ensure that all subdomains of our phishing domain, as well as the domain itself, will resolve to our Humble Chameleon server. Once DNS is correctly resolving your domain, you can issue a LetsEncrypt cert for the domain.

### Get a cert
You can use Certbot (should be installed from the 'setup' script) to issue a LetsEncrypt cert for the phishing domain. It will need to bind ports 80 and 443 so stop nginx or any other web servers first:
```
sudo su
systemctl stop nginx
certbot certonly
```
If this is your first time running Certbot, then you may need to answer some questions before getting to the certificate creation part. When prompted for 'How would you like to authenticate with the ACME CA?', select option 1 to 'Spin up a temporary webserver (standalone)'. It will then prompt you for domain names. You should enter your phishing domain, followed by all of the subdomains you may potentially target like so:
```
phishy.com, www.phishy.com, vpn.phishy.com, targetsub.phishy.com, owa.phishy.com, login.phishy.com
```
If all goes well, you should now have a cert for the domain.

### Set up nignx config
Humble Chameleon leverages nginx in order to handle TLS for multiple phishing domains. Each phishing domain must have an nginx config that points it to our Humble Chameleon server running on port 4000. Use the 'add_domain' script in the 'setup' directory to automate this step:
```
cd setup
sudo su
./add_domain.sh
```
Simply enter your phishing domain when prompted and it will create the necessary config in the nginx sites-available directory and create a symlink in the sites-enabled directory. Double check that the lines for 'ssl_certificate' and 'ssl_certificate_key' are referenceing the correct location for your LetsEncrypt cert that you just set up:
```
sudo su
vim /etc/nginx/sites-available/phishy.conf
```
You can then restart nginx:
```
systemctl start nginx
exit #leave root context
```

Check out the next Wiki page on how to use Humble Chameleon to attack web pages.