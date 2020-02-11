Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:RejectSign>
         <!--Токен полученный методом Authenticate-->
         <syn:authToken>a4b38e47-7549-486e-a7c7-cf6479ce07c0</syn:authToken>
         <!--Тип документооборота, для внутреннего указываем SentInternal, полный перечень доступен в описании API-->
         <syn:flowType>SentInternal</syn:flowType>
         <syn:rejectSign>
            <!--Комментарий-->
            <mid:Comment>Гипотетическая причина отказа</mid:Comment>
            <!--ИД документа по которому отправляем отказ в подписании-->
            <mid:DocumentId>a7568095-a030-4513-af86-0da2a33e2aae</mid:DocumentId>
            <!--Ящик организации-->
            <mid:From>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</mid:From>
            <!--ИД подразделения отправителя-->
            <mid:FromDepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</mid:FromDepartmentId>
         </syn:rejectSign>
      </syn:RejectSign>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <RejectSignResponse xmlns="http://synerdocs.ru"/>
   </s:Body>
</s:Envelope>
```