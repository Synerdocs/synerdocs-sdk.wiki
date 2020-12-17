Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetDraftDocumentCard>
         <syn:authToken>5768828d-d134-4fb8-be1c-0e1da23ca7a7</syn:authToken>
         <syn:documentId>0077f9a5-8aeb-454a-9939-ed8f9ad3226a</syn:documentId>
      </syn:GetDraftDocumentCard>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetDraftDocumentCardResponse xmlns="http://synerdocs.ru">
         <GetDraftDocumentCardResult>PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0id2luZG93cy0xMjUxIj8+DQo8yuDw8u736uAgyOTU4OnrPSJXQl9ET0NDQVJEXzE3MTIyMDIwX2Y2NzYwYzIxLTFiYzUtNGJmYy05NWVhLTQ3ZjBlNTk0ZjY1OSIgwuXw8dTu8Ow9IjEuMDAiIM3g6OzE7uo9ItLl8fIiIHhtbG5zPSJodHRwOi8vc3luZXJkb2NzLnJ1L2NhcmRzY2hlbWFzL3N5bmVyZG9jc19kb2N1bWVudF9jYXJkX3diLnhzZCI+DQogIDzE7urz7OXt8iDS6O/E7uo9IsTu4+7i7vAiIMTg8uDE7uo9IjE3LjEyLjIwMjAiIM3u7OXwxO7qPSIxMjMiIC8+DQo8L8rg8PLu9+rgPg==</GetDraftDocumentCardResult>
      </GetDraftDocumentCardResponse>
   </s:Body>
</s:Envelope>
```

