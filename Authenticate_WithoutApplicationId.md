Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:Authenticate> 
         <syn:login>grad</syn:login>         
         <syn:password>DxB1gma3</syn:password> 
      </syn:Authenticate>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <AuthenticateResponse xmlns="http://synerdocs.ru">
         <AuthenticateResult>918706f7-f125-4c71-88e8-1305310ed6c3</AuthenticateResult>
      </AuthenticateResponse>
   </s:Body>
</s:Envelope>
```