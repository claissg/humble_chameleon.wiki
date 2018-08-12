# Humble Chameleon

Humble Chameleon is a web application built on Node.js to perform man-in-the-middle attacks against web pages. It achieves this by translating references to phishing domains with references to target websites in HTTP headers as well as actual POST data and web content. Each request to the Humble Chameleon server is handled by an asynchronous JavaScript function allowing it to handle a large number of requests at the same time just like a real web server. Using this technique, it is possible to steal credentials and user sessions, even if 2FA is enabled, disallow users from logging off and killing their sessions, hide phishing activities behind benign content, and even categorize phishing domains.

![humble chameleon logo](https://github.com/claissg/humble_chameleon/blob/master/wiki/logo.png)

To hide phishing activities, Humble Chameleon uses a concept of primary and secondary target domains. The primary domain is set to attack a benign website so that automated scanners will not find any malicious content on the phishing page. The secondary domain is set to attack the web service that we want to gain access to. The secondary domain is only triggered when web requests match certain attributes defined by the attacker.

# Shout-outs
While developing Humble Chameleon, we learned that there are several other researchers doing some awesome work on attacking 2FA or using this same technique for other attacks. Check out their tools, and let me know if I'm missing anyone:

#### Evilginx2
Kuba Gretzky [@mrgretzky](https://twitter.com/mrgretzky):
[https://github.com/kgretzky/evilginx2](https://github.com/kgretzky/evilginx2)

#### Judas
Jonathan Cooper [@yaadmancooper](https://twitter.com/yaadmancooper):
[https://github.com/JonCooperWorks/judas](https://github.com/JonCooperWorks/judas)


#### CredSniper
Mike Felch [@ustayready](https://twitter.com/ustayready):
[https://github.com/ustayready/CredSniper](https://github.com/ustayready/CredSniper)

#### Reelphish
Pan Chan [@panhchan](https://twitter.com/panhchan), Trevor Haskell [@xornorxor](https://twitter.com/xornorxor):
[https://github.com/fireeye/ReelPhish](https://github.com/fireeye/ReelPhish)


#### BluecoatURLFilteringBypass
Arno0x0x [@Arno0x0x](https://twitter.com/Arno0x0x):
[https://github.com/Arno0x/BluecoatURLFilteringBypass](https://github.com/Arno0x/BluecoatURLFilteringBypass)
