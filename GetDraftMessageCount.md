Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetDraftMessageCount>
         <syn:authToken>5768828d-d134-4fb8-be1c-0e1da23ca7a7</syn:authToken>
         <syn:boxId>2cda705213c24cbf96c442e0bf56808e@synerdocs.ru</syn:boxId>
      </syn:GetDraftMessageCount>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetDraftMessageCountResponse xmlns="http://synerdocs.ru">
         <GetDraftMessageCountResult>6</GetDraftMessageCountResult>
      </GetDraftMessageCountResponse>
   </s:Body>
</s:Envelope>
``` 