When you are click `sign in` button, the WP device `POST`s `discoveryservice.windowsphone.com/manifest` with WWW-Form body and waiting of XML body, using `Nexus` protocol (what it is?).
```
>>> POST discoveryservice.windowsphone.com/manifest
(headers) {
  'cache-control': 'no-cache',
  connection: 'Keep-Alive',
  pragma: 'no-cache',
  'content-type': 'application/x-www-form-urlencoded',
  accept: 'application/xml',
  'accept-charset': 'UTF-8',
  'accept-encoding': 'gzip, deflate',
  'user-agent': 'Mozilla/4.0 (compatible; IEMobile/10.0;)',
  'x-windows-phone-nexus-protocol-version': '1.0',
  'content-length': '270',
  host: 'discoveryservice.windowsphone.com'
}
(body application/x-www-form-urlencoded) {
  DeviceUniqueID: <DEVICE ID>,
  Manufacturer: <Manufacturer name, as example: NOKIA>,
  Model: <Model name>,
  OSVersion: <OS version>,
  NetworkMobileOperator: <Name or empty, if no SIM in the phone>,
  BillingMobileOperatorID: <ID or empty, if no SIM in the phone>,
  Locale: <Locale ID>,
  Dogfood: 'false', (?)
  CommercializedCountry: <Country ISO name>,
  HomeOperatorNumericName: <Name or empty, if no SIM in the phone>
}
```
I dont know what server should return. ;( IT IS RETURNING ONLY THIS ON MY PHONE😭 <br />
<img width="384" height="338" alt="изображение" src="https://github.com/user-attachments/assets/ac72e980-44fa-446e-abe2-aab73087bffc" />
May server should return endpoints? Idk ;/
