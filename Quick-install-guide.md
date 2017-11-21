**_You are on the classical installation guide to install a vanilla asterism. You need a server, and a browser interface (on a computer, a tablet, a mobile phone...)_**

(If you are an end user that need to install _asterism_ for domotics, please go to the asterism-for-domotics project here: https://github.com/gxapplications/asterism-for-domotics). The vanilla _asterism_ is the nude kernel, with no domotics feature inside.

# Hardware prerequisites

1. A local network (private Wifi, cable network, ...),
1. A (small) server that will remain ON (a Raspberry Pi2 for example) and accessible through your local network (It is highly recommended that your server is not accessible from the outside of your local network: security is not yet implemented),
1. A browser (Chrome browser recommended) installed on your favorite device and having access to your local network.


# Software prerequisites

1. Git... obviously,
1. NodeJS, version >= 7.0.0, installed on the server. Available via your favorite package manager (Apt-get, Homebrew, ...), or [on the NodeJS website](https://nodejs.org/en/),
1. NPM manager (often installed with NodeJS), version >= 3.10, installed on the server,
1. A good Internet connection during installation process,
1. An access to a shell console (for installation, to start the application, ...).
1. OpenSSL software is optional, to work in HTTPS with auto-signed certificates.


# Compatibility

- Tested & developped with NodeJS versions: 7.10.1, 8.1.3
- Compatible from NodeJS v7.x, through Babel & Webpack to support EcmaScript 2017 syntax
- Tested and compatible only with Google Chrome. Can be used under Chromium, but Speech & voice Recognition won't work.
