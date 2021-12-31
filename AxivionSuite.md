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

## Viewing the software-erosion data of SEE's implementation in SEE

1. In the scene _SEEWorld_ in the game object _Scene Settings_ activate the component _DashboardRetriever_. The base URL must be `https://stvive.informatik.uni-bremen.de:9443/axivion/projects/SEE/`, the public key is listed below, and the API Token can be retrieved from the Axivion Dashboard by the _Preferences_ menu entry of the menu that unfolds when you click on your user name in the top right corner. This click will lead you to another page, where you can hit the "Create new Token" button in the section "Application Tokens". The token should be a "General Purpose" token. Copy and paste this token into the Token field of the _DashboardRetriever_ component in SEE via the inspector.
2. In the code city showing the data for SEE's implementation, select the appropriate GXL file in the "Data Files" section. An RFG file from which to extract the RFG file can be retrieved from the project overview on the [starting page of the Axivion Dashboard](https://stvive.informatik.uni-bremen.de:9443/axivion/) by selecting the project _SEE_ and then "Download RFG File". Note that you need the Axivion Suite to process this file. If you have access to the Axivion Suite (it is installed on `stvive.informatik.uni-bremen.de`), you can either use the tool _Gravis_ or _rfgexport_ to export a GXL file from the RFG file. Consult an expert on this.
3. In the section _Attributes of software erosions_ of the "SEECity" component of the code-city object, turn on "Show inner erosions" and "Show leaf erosions".
4. Then generate the visualization for this code city as usual.

Public key:

```
3082020A0282020100B20ACB6E1639D673B6AF9E9F36578F66068AFDA50327DC2AB0F804E2F83765BCB7AD74FED31EC8812FF9AA9C2461D53F7DC08449C765F0ECFA9C0787B9D1E1AE92F8D1919EDB6871E70601DB0834FF34389EDBA30BFF48F3EA8D07786E976B04F5232AC3A63D07DA5EAD5F5450026C9E2FB9294D32FC0172E9F0DFF33CDCB35180DB22E6985C15B02BBFAD02499D0E52AA916ADD5F9E7A40E22B8EC5427E02E47FD78CFEF30B5A2EDB53EA47E8B70230FB9EAE57B4B7042BD8829F67F4DCDA0230BB933741AF42992CD9164C4F5E2C126A46DC42AE5BD22682C97880F8D0A82FA36FEC89CE9318E0DE2CAA3352F92F6231B18DF29913445AA323931106B0764066DB4A2F8764CE4FAC2500F5A084AE3133C6C82D18181655FC1050629257A54B44FBACB1BE43E51C7FA80DD7CE68D2F86AF448CA2E03B3C81A1289AA355E926CF221D881BFCD82BE7B0FA99F1B04A95D23F9B030B6CDF81E90197868BC72F314E2DFBA5F9965517F8C33BF056C0050DB08D285C988EFF7F212CC9D652E70B8FE67BC632F17ECFAE57603F5592C831951442F821575139D193B4DC4F2EB46FEE09495CCF67259A3F4516873612582B84512019A1157F621B46D45BCEE471BCE855C068B701F40C4CBB78F8E11550C83D7E6897967FD0B90C4BD25B0E388449266293CF52814112B7F1A95A8EC3D6CBB5567B6B0916A995D5EB8254E31647B2F810203010001
```