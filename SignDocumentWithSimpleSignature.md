Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:SignDocumentWithSimpleSignature>
         <!--Токен полученный методом Authenticate-->
         <syn:authToken>09bde34d-1787-4cef-801c-e2ce1e36e229</syn:authToken>
         <!--Тип документооборота, для внутреннего указываем SentInternal, полный перечень доступен в описании API-->
         <syn:flowType>SentInternal</syn:flowType>
         <syn:signature>
            <!--ИД подписываемого документа-->
            <mid:DocumentId>77bff994-224f-418a-bd48-5feb8dacd04c</mid:DocumentId>
            <!--ИД подписи-->
            <mid:Id>eb262b51-4159-4e55-bf22-6cdfc1a4662a</mid:Id>
            <!--Контент подписи-->
            <mid:Raw>PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0id2luZG93cy0xMjUxIiBzdGFuZGFsb25lPSJ5ZXMiPz4NCjzP8O7x8uD/3c/E7urz7OXt8uAgxODy4NHu5+Tg7ej/PSIyMDIwLTAyLTEwVDEzOjI2OjUxLjM5OTMxMTdaIiDC5fDx6P89IjEuMCIg1eX4wPLw6OHz8u7iPSJkSlBwWnJxNkl3N3ZoTVRVN2FpVlZJb21vTUJDYVFmWGVZM3cvNkdYcXBvOENpSHl6SkxqMzEza2FmcUJzSStMTWcxa3FxL0E4OFRqQzlHdUlHVHZYdz09IiDV5fjE7urz7OXt8uA9IlVGTE1USW15VWU2c0FJU3pGTExnMGhvaCtmNmVaZDlxSVFTbkl3UFRaVDdPYTdUWXVabjdDM2oxZENaSFRnMXh3NW9YdEVPYkdheHl5c01DZjViVkt3PT0iIMru5M/w7uLl8OroPSJidUlUdE96NGxIZlVKT01zL0Z0enNndFY4ZFNxK0NOaDVYVkdYQUJsdlBnY1JCbU85SkY5SEppazN1SG4xR2l4NTUvSmJ5ZnFnaGhkV3NsNFEwK2hWdz09Ij4NCiAgPNDl6uLo5+jy+8/w7vHy7undzyDN4Ojs5e3u4uDt6OXO8OPg7ejn4Pbo6D0izs7OIMTu4uXw6OUiIM7D0M09IjUxODgyNTQ2NzI1MjQiIMjNzT0iMzY1NTEyMTcxNyIgys/PPSIzNDI4NDU3OTUiIMTu6+bt7vHy/D0iyuvg5O7i+ejqIiDUyM49ItHs6PDt7uIgwuDx6Ovo6SDP5fLw7uLo9yIg0c3Iy9E9IjA1NDMwMTQ2NjE5IiBFLW1haWw9InNtaXJub3ZAdGVzdC5ydSIgLz4NCjwvz/Du8fLg/93PxO7q8+zl7fLgPg==</mid:Raw>
            <!--Ящик отправителя-->
            <mid:SenderBoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</mid:SenderBoxId>
            <!--ИД подразделения-отправтеля-->
            <mid:SenderDepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</mid:SenderDepartmentId>
         </syn:signature>
      </syn:SignDocumentWithSimpleSignature>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <SignDocumentWithSimpleSignatureResponse xmlns="http://synerdocs.ru"/>
   </s:Body>
</s:Envelope>
```