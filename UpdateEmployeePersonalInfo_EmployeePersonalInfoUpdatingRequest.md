Запрос:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header/> 
  <s:Body>
    <UpdateEmployeePersonalInfo xmlns="http://synerdocs.ru">
      <credentials xmlns:d4p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
        <!--Пользователь, который инициирует обновление реквизитов сотрудника организации, должен обладать правами администратора организации-->
        <d4p1:AuthToken>5b2938c2-f5b0-40c2-b52a-2057c3146605</d4p1:AuthToken>
        <d4p1:BoxAddress>972c1daba81d412f8d6c5bbf9706224c@synerdocs.ru</d4p1:BoxAddress>
      </credentials>
      <request xmlns:d4p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance" i:type="d4p1:EmployeePersonalInfoUpdatingRequest">
        <!--Если тот или иной реквизит не будет указан, то в случае обязательных для указания реквизитов вы получите ошибку, а в случае опциональных - они будут удалены-->
        <d4p1:Position>Специалист по ЗИ</d4p1:Position>
        <d4p1:User>
          <d4p1:Email>gra1_vs@ozero.ltd.ooo.ru</d4p1:Email>
          <d4p1:FirstName>Владимир</d4p1:FirstName>
          <d4p1:LastName>Градский</d4p1:LastName>
          <d4p1:MiddleName>Георгиевич</d4p1:MiddleName>
          <!--Номер телефона и СНИЛС обязательны, если сотруднику будет доступно подписание простой ЭП от имени организации-->
          <d4p1:Phone>89508328199</d4p1:Phone>
          <d4p1:Snils>96791645889</d4p1:Snils>
        </d4p1:User>
        <d4p1:EmployeeId>3488ad13-0c1d-4878-b63c-5d20c4d8f080</d4p1:EmployeeId>
      </request>
    </UpdateEmployeePersonalInfo>
  </s:Body>
</s:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <UpdateEmployeePersonalInfoResponse xmlns="http://synerdocs.ru">
         <UpdateEmployeePersonalInfoResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Status>
               <a:Code>0</a:Code>
               <a:Description>Операция выполнена успешно</a:Description>
               <a:Name>Success</a:Name>
            </a:Status>
            <a:ValidationResult>
               <a:Fields/>
               <a:Messages/>
               <a:Name i:nil="true"/>
               <a:Status>
                  <a:Code>0</a:Code>
                  <a:Description>Успешная проверка</a:Description>
                  <a:Name>Success</a:Name>
               </a:Status>
            </a:ValidationResult>
         </UpdateEmployeePersonalInfoResult>
      </UpdateEmployeePersonalInfoResponse>
   </s:Body>
</s:Envelope>
```