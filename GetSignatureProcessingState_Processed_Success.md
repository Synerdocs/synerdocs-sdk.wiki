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
         <syn:signatureId>439170ec-3b53-4652-9630-b370ab738625</syn:signatureId>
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
               <b:DateTime>2020-06-10T04:43:20.1752014Z</b:DateTime>
               <b:OffsetMinutes>180</b:OffsetMinutes>
            </a:FinishedAt>
            <a:Messages/>
            <!--Статус результата обработки подписи-->
            <!--Success - подпись успешно создана-->
            <a:ResultStatus>Success</a:ResultStatus>
            <a:StartedAt xmlns:b="http://schemas.datacontract.org/2004/07/System">
               <b:DateTime>2020-06-10T04:42:12.832397Z</b:DateTime>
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