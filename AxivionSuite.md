# Visual Studio Plugin

## Install the certificate for the Axivion Dashboard Server

Install the following self-signed CA certificate in your system's 
certificate store (OS/browser, Java, Python) to trust the Axivion 
Dashboard Server.

```
-----BEGIN CERTIFICATE-----
MIIFxjCCA66gAwIBAgIUAMk6014arQC2WJqh8UfJrAgQneQwDQYJKoZIhvcNAQEM
BQAwLjEsMCoGA1UEAwwjY2E6IHN0dml2ZS5pbmZvcm1hdGlrLnVuaS1icmVtZW4u
ZGUwHhcNMjEwNDIwMTU0MDE2WhcNMzEwNDI4MTU0MDE2WjAuMSwwKgYDVQQDDCNj
YTogc3R2aXZlLmluZm9ybWF0aWsudW5pLWJyZW1lbi5kZTCCAiIwDQYJKoZIhvcN
AQEBBQADggIPADCCAgoCggIBAN0yRhOkMMlMGN4YzSLBpC94MKRAttBcIgb2+nEg
8kCLaU6nfVaN8GcsaeRJKK98XpEHZVSTNkAj8WCOmGOq0EX1AF9ZosTHap9xxsAM
EKiiU5qIomxtTt3k4z6nDsY/dnHBiw9tfN6XO7KOgdFzul1Pov2pYJyrlpWJ4TNY
mJsYXfWpUA3+2f7kEudlybcXfY4g3aALULv8dfemr5ucFGJtFW6h5tmF8dUkYjFd
wG7sUDbWCh+7YEca1T2ZTL7xQsKBir/Kl0HgOROf9y4nZGBABFqzGH9LGKcdgcut
KVMrNVASlJuClIQT7MA6SwR6xMyqb9mV/Xd8VQO4QDv21FN4BEUl5PRcg9XIiY54
j6Hf0jkH+fZL8KwV6QHBiCubjNtS8HvfedHQ39FCneR/k7gOR5TBah7g70Ty+zRe
fG+TJlbFyjZ/cbPTOOrROwQeU/T+YfZeNC13NrQCWp9YK9HJMqlLOyFJfdF5JvGu
DScOQGDjfoWI7M94yFxL007vWHOi/YOnYpG29ikrdBxxtHESg8PjwRqWvgZ9UhAw
TsT2Er7rhZ/QALHNMDAxh0xapbuXstYkceknwUVSiHcRmMht8ZnTad6fleCCHz73
T+7S17FNpS8vL4mVajTPaQ5WiYfP/dTfWlCZwMzkBEJqOp1aOn5GNLefVhqSoDZI
S9m5AgMBAAGjgdswgdgwaQYDVR0jBGIwYIAUtISd18R3ue9DjOHMsLQWZcnLJaih
MqQwMC4xLDAqBgNVBAMMI2NhOiBzdHZpdmUuaW5mb3JtYXRpay51bmktYnJlbWVu
LmRlghQAyTrTXhqtALZYmqHxR8msCBCd5DAdBgNVHQ4EFgQUtISd18R3ue9DjOHM
sLQWZcnLJagwDwYDVR0TBAgwBgEB/wIBADALBgNVHQ8EBAMCAQYwLgYDVR0eBCcw
JaAjMCGCH3N0dml2ZS5pbmZvcm1hdGlrLnVuaS1icmVtZW4uZGUwDQYJKoZIhvcN
AQEMBQADggIBAId9lClNRAiDfB+0CdX8G/hCAh8LQuj8JQn8wLF144oDBmoI+Gn9
2Cz/K9LkhaOvGhUOWRB/nt7mhEo9as6FJVyfOO9VilYH+p8nMSJ0lo6YZfGqIreF
HsOsHNueGlgxHhCHRTUpGrG1eYFyxHvKCzUKv2mJ7jG3IXWNtnRi9ZThpOtwZIue
nyTPpdduaeEf9dv1EkuB485lX4oTeBlOIhFnN0TKQlsTiXRnXlCT2hpJ0Q9GhYWp
FMhjbR5KGzM9F/okIZE47PCQFGaiy/jM26UWbIcfZOYQ9aPlfRhbg2+LXnrtF0l6
c/nObELhmnyk6SGTdfrPDLIpIfK7m2EiKCv4BNe2J7QtIWaWT34V4aOj3llrBEa2
C5O/IJrthFkDghb5I21bi6tUz6rabuPKdd8Y/BY0iL1ITWqPAPgAcphs9dRVUhu6
t+eWfxkmeWDtDp44aTvAnnDsmRqNRlTMWzhiUBwaLkP3+SJHGDPzLplhEhMdU1s6
TM03UmhnZgbtUHr5jXfuEzjaJeR6lGuBxpagcfE2LPVpMLfIf5fugpHyejCcSKjA
W6HGD1QMYt0Rts8ejA1Vbglzx5IVR8t9YkHvOvo6/qV+78TfVd6suvCxi44ervwY
m0CC7Q0ewbtxIIKSe1D5pMNSse2CGzrunTPibCRXNcEqBsRq4pD4EVbx
-----END CERTIFICATE-----
```

Save this certificate in a file "axivion.crt".

To do so on a Windows machine, follow these steps (see also [here](https://www.thesslstore.com/knowledgebase/ssl-install/how-to-import-intermediate-root-certificates-using-mmc/)):

1. On your Windows computer, click Start and type `mmc.exe`.
2. In the MMC window, go to File > Add/Remove Snap-in.
3. In the Add or Remove Snap-ins window, select Certificates and click Add.
4. In the Certificates Snap-in window, select Computer account, click Next, select Local computer, and click Finish.
5. In the Add or Remove Snap-in window, click OK.
6. In the MMC window on the Windows Server host, expand the Certificates (Local Computer) node and select the _Trusted Root Certification Authorities_ folder.
7. In the Actions pane, go to More Actions > All Tasks > Import.
8. In the Certificate Import wizard, click Next and browse to the location where the certificate "axivion.crt" is stored.
9.  Select the certificate file and click Open. To display your certificate file type, you can select its file format from the File name drop-down menu.

## Download, install, and configure the Visual Studio Plugin

1. Go to the [Axivion Dashboard](https://stvive.informatik.uni-bremen.de:9443/axivion/). The necessary credentials can be received from Rainer.
2. After having logged in, click on the book icon at the top right corner to unfold a menu. Select the menu entry _Visual Studio Plugin_.
3. On the next page, select your version of _Visual Studio_. This will start the download of the Visual Studio plugin. Select "Open with VisualStudioLauncher.vsix" and install the plugin.
4. Then follow the instruction provided [here](https://stvive.informatik.uni-bremen.de:9443/axivion/doc/user_interface/vsplugin/index.html) and in particular the instructions on how to configure the plugin provided [here](https://stvive.informatik.uni-bremen.de:9443/axivion/doc/user_interface/vsplugin/configuration/index.html). The URL of the Axivion Dashboard must be `https://stvive.informatik.uni-bremen.de:9443/axivion`.
5. If you have installed the Axivion Dashboard Server certificate as described above, a dialog should open asking you for your credentials for the Axivion Dashboard. These are the same you have used to login to the [Axivion Dashboard](https://stvive.informatik.uni-bremen.de:9443/axivion/).

