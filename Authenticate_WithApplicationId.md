Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:Authenticate>         
         <syn:login>kolos_ab</syn:login>         
         <syn:password>Dxb1gma3</syn:password>
         <syn:applicationId>21a53974-43cf-4e7e-95be-cb9643820343</syn:applicationId>         
      </syn:Authenticate>
   </soapenv:Body>
</soapenv:Envelope>
```
Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <AuthenticateResponse xmlns="http://synerdocs.ru">
         <AuthenticateResult>d4022288-d286-400a-bdbb-1b70f4fc5b75</AuthenticateResult>
      </AuthenticateResponse>
   </s:Body>
</s:Envelope>
```