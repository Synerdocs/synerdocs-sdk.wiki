Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetBoxes>
         <!--Используем токен полученный методом Authenticate-->
         <syn:authToken>918706f7-f125-4c71-88e8-1305310ed6c3</syn:authToken>
      </syn:GetBoxes>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetBoxesResponse xmlns="http://synerdocs.ru">
         <GetBoxesResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:BoxInfo>
               <a:Address>_DISI__OOO_Diriektum_1835056809_184101001@synerdocs.ru</a:Address>
               <a:Inn>1835056809</a:Inn>
               <a:InvoiceReglamentAccepted>true</a:InvoiceReglamentAccepted>
               <a:InvoiceUserReglamentAccepted>false</a:InvoiceUserReglamentAccepted>
               <a:Kpp>184101001</a:Kpp>
               <a:Name>ООО Директум</a:Name>
               <a:OrganizationId>221</a:OrganizationId>
               <a:OrganizationName>ООО Директум</a:OrganizationName>
               <a:OrganizationType>LegalEntity</a:OrganizationType>
               <a:ServiceReglamentAccepted>true</a:ServiceReglamentAccepted>
            </a:BoxInfo>
            <a:BoxInfo>
               <a:Address>OOO__Vaildbierriz__7721546864_123456789@synerdocs.ru</a:Address>
               <a:Inn>7721546864</a:Inn>
               <a:InvoiceReglamentAccepted>true</a:InvoiceReglamentAccepted>
               <a:InvoiceUserReglamentAccepted>false</a:InvoiceUserReglamentAccepted>
               <a:Kpp>997750001</a:Kpp>
               <a:Name>ООО "Вайлдберриз"</a:Name>
               <a:OrganizationId>528</a:OrganizationId>
               <a:OrganizationName>ООО "Вайлдберриз"</a:OrganizationName>
               <a:OrganizationType>LegalEntity</a:OrganizationType>
               <a:ServiceReglamentAccepted>true</a:ServiceReglamentAccepted>
            </a:BoxInfo>
            <a:BoxInfo>
               <a:Address>a54d0950a7764ca7a79ad5a6c651fa6c@synerdocs.ru</a:Address>
               <a:Inn>1823663238</a:Inn>
               <a:InvoiceReglamentAccepted>true</a:InvoiceReglamentAccepted>
               <a:InvoiceUserReglamentAccepted>true</a:InvoiceUserReglamentAccepted>
               <a:Kpp>321501001</a:Kpp>
               <a:Name>ООО Звездный</a:Name>
               <a:OrganizationId>1440</a:OrganizationId>
               <a:OrganizationName>ООО Звездный</a:OrganizationName>
               <a:OrganizationType>LegalEntity</a:OrganizationType>
               <a:ServiceReglamentAccepted>true</a:ServiceReglamentAccepted>
            </a:BoxInfo>
            <a:BoxInfo>
               <a:Address>972c1daba81d412f8d6c5bbf9706224c@synerdocs.ru</a:Address>
               <a:Inn>3221399519</a:Inn>
               <a:InvoiceReglamentAccepted>true</a:InvoiceReglamentAccepted>
               <a:InvoiceUserReglamentAccepted>true</a:InvoiceUserReglamentAccepted>
               <a:Kpp>322101001</a:Kpp>
               <a:Name>ПАО Озерный</a:Name>
               <a:OrganizationId>1478</a:OrganizationId>
               <a:OrganizationName>ПАО Озерный</a:OrganizationName>
               <a:OrganizationType>LegalEntity</a:OrganizationType>
               <a:ServiceReglamentAccepted>true</a:ServiceReglamentAccepted>
            </a:BoxInfo>
            <a:BoxInfo>
               <a:Address>cbc618fcb18a43268d25c3291f060d8d@synerdocs.ru</a:Address>
               <a:Inn>1234567890</a:Inn>
               <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
               <a:InvoiceUserReglamentAccepted>false</a:InvoiceUserReglamentAccepted>
               <a:Kpp>123456789</a:Kpp>
               <a:Name>ООО "Контрагент"</a:Name>
               <a:OrganizationId>4049</a:OrganizationId>
               <a:OrganizationName>Общество с ограниченной ответственностью "Контрагент"</a:OrganizationName>
               <a:OrganizationType>LegalEntity</a:OrganizationType>
               <a:ServiceReglamentAccepted>true</a:ServiceReglamentAccepted>
            </a:BoxInfo>
            <a:BoxInfo>
               <a:Address>e9a984453b4f43cba3418345b5b0b321@synerdocs.ru</a:Address>
               <a:Inn>8006951452</a:Inn>
               <a:InvoiceReglamentAccepted>true</a:InvoiceReglamentAccepted>
               <a:InvoiceUserReglamentAccepted>false</a:InvoiceUserReglamentAccepted>
               <a:Kpp>545445203</a:Kpp>
               <a:Name>ООО Водород1</a:Name>
               <a:OrganizationId>5250</a:OrganizationId>
               <a:OrganizationName>ООО Водород1</a:OrganizationName>
               <a:OrganizationType>LegalEntity</a:OrganizationType>
               <a:ServiceReglamentAccepted>true</a:ServiceReglamentAccepted>
            </a:BoxInfo>
         </GetBoxesResult>
      </GetBoxesResponse>
   </s:Body>
</s:Envelope>
```