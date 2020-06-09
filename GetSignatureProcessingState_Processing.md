Метод доступен в сервисе SignatureServiceV1.svc

Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetSignatureProcessingState>
         <!--Токен пользователя-->
         <!--Должен быть указан токен пользователя, который отправлял запрос на создание подписи-->
         <syn:token>196c829e-d056-49d3-aa89-1a97531c8ba2</syn:token>
         <!--ИД подписи-->
         <!--Возвращается в ответе при вызове метода CreateCloudSignature-->
         <syn:signatureId>e3b709da-3fc0-4ea8-9fcd-1930d64d1c0e</syn:signatureId>
      </syn:GetSignatureProcessingState>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetSignatureProcessingStateResponse xmlns="http://synerdocs.ru">
         <GetSignatureProcessingStateResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.Signatures.API.Models" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:FinishedAt i:nil="true" xmlns:b="http://schemas.datacontract.org/2004/07/System"/>
            <a:Messages/>
            <a:ResultStatus>Success</a:ResultStatus>
            <a:StartedAt xmlns:b="http://schemas.datacontract.org/2004/07/System">
               <b:DateTime>2020-06-09T11:07:45.9585645Z</b:DateTime>
               <b:OffsetMinutes>180</b:OffsetMinutes>
            </a:StartedAt>
            <!--Статус обработки подписи-->
            <!--Processing - ожидает подтверждение подписания пользователем-->
            <a:Status>Processing</a:Status>
         </GetSignatureProcessingStateResult>
      </GetSignatureProcessingStateResponse>
   </s:Body>
</s:Envelope>
```