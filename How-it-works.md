## Short description ##
Once enabled on the DC Document category this app searches for a valid QRCode in the DC Document, tries to read the content and transfers the found data into the "Swiss QR Bill" fields of the official Microsoft ["QR-Bill Management for Switzerland"](https://appsource.microsoft.com/en-us/product/dynamics-365-business-central/pubid.microsoftdynsmb%7Caid.qrbillmanagementforbc%7Cpappid.98860128-1333-4598-a3da-0590804648b7?tab=overview) extension.

During this process the app tries to check if there is a Vendor bank account record for the IBAN that is included in the QR Code data.
If it is missing, the app is automatically creating a new vendor bank account record in the format **QR-X** (X is replaced with a number), assuming that one vendor might send more than one QR IBAN.

## Detailed description ##
This app subscribes to the AfterRegister event of Document Capture that is raised after the registration of the purchase invoice.
The first check is, if the automatic processing of QR Codes is [enabled on the Document Category card.](https://github.com/document-capture/swiss-qr-code/wiki/How-to-enable).