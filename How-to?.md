## How to try the script?

It's a quick way to run the script (for example on a newly/fresh installed system), download and make executable before running:

`mkdir -p ~/.local/bin/ && wget -q https://raw.githubusercontent.com/fereber/AppBuilder/master/AppBuilder -O ~/.local/bin/AppBuilder && chmod +x ~/.local/bin/AppBuilder && source ~/.profile`

## How long does it take to install the LEMP Stack?

Tested: Virtualbox + Vagrant + Ubuntu 18.04 (ubuntu/bionic64 box) - 4GB Memory 2 CPUs

-   installation: 5 minutes
-   adding a server block: 30 sec
-   adding the **first** ssl server block: **5-10 minutes** \*
-   adding the next and other ssl blocks: 30 sec

\* Generate a Diffie-Hellman parameter

So running `AppBuilder lemp` for the first time and creating the first ssl server block takes about 10-15 minutes.

## How to create self-signed certificate to simulate a HTTPS environment?

Self-signed certificates are not used for production server, but useful for localhost development!

1.  Make a server block wiht TLS on localhost with command: `AppBuilder -b example.loc --ssl`
2.  Go to chrome://settings/certificates and import the `../example.loc/letsencrypt/example.loc-local-fullchain.crt` file to the Chrome\* web browser
3.  Open your web browser and navigate to following url: <https://example.loc>

\* Chrome supports the self signed certificates

Something like that should be seen...

![Valid Self-Signed Certificate - AppBuilder](https://raw.githubusercontent.com/wiki/fereber/AppBuilder/images/AppBuilder-example-valid-HTTPS.jpg)

## How to improve some of applications or the system on desktop?

### LibreOffice

1.  LibreOffice > Tools > Options... > Advanced >> Unchecked: Use a Java runtime environment
2.  LibreOffice > Tools > Options... > Advanced >> Checked:   Enable experimental features
3.  LibreOffice > Tools > Options... > View > Icon style: Set 'Sifr' (if libreoffice-style-sifr is installed)

### Disks

If disk is HDD, apply write cache setting only on root partition.

Disks > Selecte the root partition (on HDD) > Drive Settings... > Write Cache tab > Enable: Apply Write Cache Setting
