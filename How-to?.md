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
