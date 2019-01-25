Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:DeleteEmployee>         
         <syn:credentials>
            <mid:AuthToken>4e5943fa-8899-4e12-941f-f3b9dd7c6c6b</mid:AuthToken>
            <mid:BoxAddress>a54d0950a7764ca7a79ad5a6c651fa6c@synerdocs.ru</mid:BoxAddress>
         </syn:credentials>
         <syn:employeeId>e3afd941-04a2-4ffc-8a16-ece0b44fd7b7</syn:employeeId>
      </syn:DeleteEmployee>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <DeleteEmployeeResponse xmlns="http://synerdocs.ru"/>
   </s:Body>
</s:Envelope>
```