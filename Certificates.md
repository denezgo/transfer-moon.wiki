WP device sometimes `POST`s `https://devicecertificateservice.windowsphone.com/certificaterequest` to get phone certificate.
```
>>> POST devicecertificateservice.windowsphone.com/certificaterequest
(headers) {
  'cache-control': 'no-cache',
  connection: 'Keep-Alive',
  pragma: 'no-cache',
  'content-type': 'application/pkcs10',
  accept: '*/*',
  'user-agent': 'Mozilla/4.0 (Windows Phone 7.0)',
  'content-transfer-encoding': 'base64',
  'x-windows-phone-activation-protocol-version': '2.0',
  'x-windows-phone-activation-code': '<...>',
  'x-windows-phone-device-info': 'Manufacturer:NOKIA,Model:RM-821_eu_russia_216,DeviceUniqueID:<...>,Operator:,OSVersion:8.10.14234.2,IMSI:,ComOperator:000-RU,IMEI:<...>,Locale:1033',
  'content-length': '968',
  host: 'devicecertificateservice.windowsphone.com'
}
<body is pkcs10 csr>
```
The server sends generated certificate. It is simillar to [`dcs.windowsphone.net/dcs/certificaterequest`](https://github.com/ReLiveWP/ReLiveWP/blob/main/docs/known_domains.md#dcswindowsphonenet). [See this certificate generation code](https://github.com/ReLiveWP/ReLiveWP/blob/main/ReLiveWP.Backend.DeviceRegistration/Certificates/WP7CertificateService.cs).
