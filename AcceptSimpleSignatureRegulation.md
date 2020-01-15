Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel">
   <soapenv:Header/>
   <soapenv:Body>
   	<!--Перед принятием регламента необходимо подключить возможность использования ПЭП для организации-->
      <syn:AcceptSimpleSignatureRegulation>
         <syn:credentials>
            <!--Используем токен полученный методом Authenticate-->
            <mid:AuthToken>742627e1-f926-4f22-ace8-e64932876acb</mid:AuthToken>
            <!--Используем ящик полученный методом GetBoxes-->
            <mid:BoxAddress>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</mid:BoxAddress>
         </syn:credentials>
         <syn:request/>
      </syn:AcceptSimpleSignatureRegulation>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <AcceptSimpleSignatureRegulationResponse xmlns="http://synerdocs.ru">
         <AcceptSimpleSignatureRegulationResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Status>
               <a:Code>0</a:Code>
               <a:Description>Операция выполнена успешно</a:Description>
               <a:Name>Success</a:Name>
            </a:Status>
            <a:ValidationResult i:nil="true"/>
            <a:RegulationRecommendationsMessage>Рекомендации по организации процедуры идентификации сотрудников организации.</a:RegulationRecommendationsMessage>
            <a:RegulationRecommendationsUrl>https://www.synerdocs.ru/upload/simple_identification.pdf</a:RegulationRecommendationsUrl>
         </AcceptSimpleSignatureRegulationResult>
      </AcceptSimpleSignatureRegulationResponse>
   </s:Body>
</s:Envelope>
```