Запрос:

```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header/>
  <s:Body>
    <UpdateSetting xmlns="http://synerdocs.ru">
      <credentials xmlns:d4p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
       <!--При обновлении настроек сотрудника организации пользователь, который инициирует обновление должен обладать правами администратора организации-->
        <d4p1:AuthToken>5b2938c2-f5b0-40c2-b52a-2057c3146605</d4p1:AuthToken>
        <d4p1:BoxAddress>972c1daba81d412f8d6c5bbf9706224c@synerdocs.ru</d4p1:BoxAddress>
      </credentials>
      <request xmlns:d4p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
        <d4p1:SettingEntity>
         <!--Тип сущности, для которой происходит обновление настроек-->
          <d4p1:EntityType>
           <!--17 - сотрудник организации-->
            <d4p1:Code>17</d4p1:Code>           
          </d4p1:EntityType>
          <!--ИД сущности, для которой обновляются настройки. В данном случае ИД сотрудника организации-->
          <d4p1:Id>3488ad13-0c1d-4878-b63c-5d20c4d8f080</d4p1:Id>
        </d4p1:SettingEntity>
        <!--Тип обновляемой настройки-->
        <d4p1:SettingType>
          <!--16 - возможность использования простой ЭП-->
          <d4p1:Code>16</d4p1:Code>
        </d4p1:SettingType>
        <d4p1:SettingValue>
          <!--Новое значение обновляемой настройки-->
          <d4p1:ValueText>true</d4p1:ValueText>
          <!--Тип значения обновляемой настройки-->
          <d4p1:ValueType>
            <!--1 - boolean-->
            <d4p1:Code>1</d4p1:Code>
          </d4p1:ValueType>
        </d4p1:SettingValue>
      </request>
    </UpdateSetting>
  </s:Body>
</s:Envelope>
```

Ответ
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <UpdateSettingResponse xmlns="http://synerdocs.ru">
         <UpdateSettingResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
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
         </UpdateSettingResult>
      </UpdateSettingResponse>
   </s:Body>
</s:Envelope>
```