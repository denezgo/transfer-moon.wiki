When you are click `sign in` button, the WP device `POST`s `discoveryservice.windowsphone.com/manifest` with WWW-Form body and waiting of XML body.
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
Server should return list of endpoints:
```
<<< 200 OK
<?xml version="1.0" encoding="utf-8" ?>
<ClientManifest
    Timestamp="2012-03-14T12:35:12Z"
    xmlns="http://schemas.microsoft.com/Wps/2011/Nexus/ClientManifest" 
    xmlns:xsd="http://www.w3.org/2001/XMLSchema" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <Endpoints>
    <Endpoint Moniker="Wps.Dcs.ActivationService" BaseUri="https://devicecertificateservice.windowsphone.com/" TimeToLive="P1D"/>
    <Endpoint Moniker="WPComFamilyRoomP" BaseUri="https://www.windowsphone.com/" TimeToLive="P1D"/>
    <Endpoint Moniker="WPComLocationShareP" BaseUri="https://www.windowsphone.com/" TimeToLive="P1D"/>
  </Endpoints>
</ClientManifest>
```
(i stealed this from windows 8 discord: https://discord.com/channels/1279105512025362587/1322902402235371562/1503116419825533009)
You can see the full example of manifest there: ~~http://77.37.156.178:5000/manifest~~ (shutdowned, see there: https://github.com/denezgo/attempt-to-revive-the-wp-online-services/blob/main/full_manifest_example.xml)

Then the WP device going to get the device certificate. Read about it [there](https://github.com/denezgo/attempt-to-revive-the-wp-online-services/wiki/Certificates).
After the certificate get, the WP device `GET`s login page:
```
>>> GET login.live.com/ppsecure/InlineConnect.srf?id=80601&Platform=Phone8.1&mkt=en-US&ctc=0
```
**UPDATE: Now shows `You can't use your Microsoft account here`**
After the login, the WP device `POST`s `login.live.com` with SOAP:
```
>>> POST login.live.com/RST.srf
(body i don't remember)
```