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
            <a:FinishedAt xmlns:b="http://schemas.datacontract.org/2004/07/System">
               <b:DateTime>2020-06-09T11:13:17.1975314Z</b:DateTime>
               <b:OffsetMinutes>180</b:OffsetMinutes>
            </a:FinishedAt>
            <a:Messages>
               <a:ProcessingMessage>
                  <a:Message>Пользователь не подтвердил операцию</a:Message>
                  <a:SeverityLevel>Error</a:SeverityLevel>
               </a:ProcessingMessage>
            </a:Messages>
            <!--Статус результата обработки подписи-->
            <!--Error - произошла ошибка-->
            <a:ResultStatus>Error</a:ResultStatus>
            <a:StartedAt xmlns:b="http://schemas.datacontract.org/2004/07/System">
               <b:DateTime>2020-06-09T11:07:45.9585645Z</b:DateTime>
               <b:OffsetMinutes>180</b:OffsetMinutes>
            </a:StartedAt>
            <!--Статус обработки подписи-->
            <!--Processed - Обработка заверешена-->
            <a:Status>Processed</a:Status>
         </GetSignatureProcessingStateResult>
      </GetSignatureProcessingStateResponse>
   </s:Body>
</s:Envelope>
```