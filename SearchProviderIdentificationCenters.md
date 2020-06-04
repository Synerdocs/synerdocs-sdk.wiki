Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:SearchProviderIdentificationCenters>         
         <syn:credentials>
            <!--Пользователь, которому выдан authToken должен иметь доступ к организации с boxId-->
            <!--Обязательный параметр-->
            <mid:AuthToken>f4c540ca-934f-44a1-852c-a583448cf1e4</mid:AuthToken>
            <!--Идентификатор ящика организации-->
            <!--Обязательный параметр-->
            <mid:BoxAddress>7acd463d4746499086b3d3688b6f0423@synerdocs.ru</mid:BoxAddress>
         </syn:credentials>         
         <syn:request>
            <!--Статус работы центра идентификации (действующий или недействующий)-->
            <!--Обязательный параметр-->
            <mid:ActivityStatus>
               <!--Значение из перечисления ActivityStatus-->
               <!--1 - Действующий-->
               <mid:Code>1</mid:Code>            
            </mid:ActivityStatus>
            <!--Тип провайдера облачной ЭП-->
             <!--Обязательный параметр-->
            <mid:CloudProviderType>
               <!--Значение из перечисления CloudProviderType-->
               <!--1 - Калуга Астрал-->
               <!--В данном случае указание 2 - Калуга Астрал MyDSS (KalugaDss) приведет к ошибке, так как список центров идентификации не зависит от технологии подписания--> 
               <mid:Code>1</mid:Code>    
            </mid:CloudProviderType>
            <!--Код региона субъекта РФ-->
            <!--Обязательный параметр-->
            <mid:RegionCode>77</mid:RegionCode>
         </syn:request>
      </syn:SearchProviderIdentificationCenters>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <SearchProviderIdentificationCentersResponse xmlns="http://synerdocs.ru">
         <SearchProviderIdentificationCentersResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:IdentificationCenters>
               <a:ProviderIdentificationCenter>
                  <a:ActivityStatus>
                     <a:Code>1</a:Code>
                     <a:Description>Действующий</a:Description>
                     <a:Name>Active</a:Name>
                  </a:ActivityStatus>
                  <a:IdentificationCenter>
                     <a:Address>,77,,Москва г,,Дмитровское ш,60,,516</a:Address>
                     <a:Emails xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
                        <b:string>yv@finbisnes.ru</b:string>
                     </a:Emails>
                     <a:Id>2fb5681e-102a-4ca7-b1da-ffb9d0b777e2</a:Id>
                     <a:Latitude>37.567446</a:Latitude>
                     <a:Longitude>55.8529</a:Longitude>
                     <a:Name>ООО БухОбслуживание ФинБизнес</a:Name>
                     <a:PhoneNumbers xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
                        <b:string>+7 (495) 642-71-87</b:string>
                     </a:PhoneNumbers>
                     <a:RegionCode>77</a:RegionCode>
                     <a:Schedule>9:00-18:00</a:Schedule>
                  </a:IdentificationCenter>
                  <a:IdentificationCenterExternalId>3e4f2334-1dec-4b84-ab8b-9c5d7ae0dc52</a:IdentificationCenterExternalId>
               </a:ProviderIdentificationCenter>
               <a:ProviderIdentificationCenter>
                  <a:ActivityStatus>
                     <a:Code>1</a:Code>
                     <a:Description>Действующий</a:Description>
                     <a:Name>Active</a:Name>
                  </a:ActivityStatus>
                  <a:IdentificationCenter>
                     <a:Address>111123,77,,,,Энтузиастов,56,32,209</a:Address>
                     <a:Emails xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
                        <b:string>msk@astralnalog.ru</b:string>
                     </a:Emails>
                     <a:Id>9cd77a50-a9db-4d35-b73b-cd58573fddc7</a:Id>
                     <a:Latitude>37.764158</a:Latitude>
                     <a:Longitude>55.75982</a:Longitude>
                     <a:Name>ООО "Астрал-М"</a:Name>
                     <a:PhoneNumbers xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
                        <b:string>8-495-663-73-58 доб.777</b:string>
                     </a:PhoneNumbers>
                     <a:RegionCode>77</a:RegionCode>
                     <a:Schedule>пн-пт с 9:00 до 18:00</a:Schedule>
                  </a:IdentificationCenter>
                  <a:IdentificationCenterExternalId>ad6a3287-3e3b-4859-bfc4-279debb63b01</a:IdentificationCenterExternalId>
               </a:ProviderIdentificationCenter>
               <a:ProviderIdentificationCenter>
                  <a:ActivityStatus>
                     <a:Code>1</a:Code>
                     <a:Description>Действующий</a:Description>
                     <a:Name>Active</a:Name>
                  </a:ActivityStatus>
                  <a:IdentificationCenter>
                     <a:Address>115114,77,,,,Кожевнический 1-й,10,,</a:Address>
                     <a:Emails xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
                        <b:string>gudig@1ab.ru</b:string>
                        <b:string>kaldm@1ab.ru</b:string>
                     </a:Emails>
                     <a:Id>933a6970-fe05-4b3d-a1ab-cdcf93b87bf3</a:Id>
                     <a:Latitude>37.646824</a:Latitude>
                     <a:Longitude>55.72666</a:Longitude>
                     <a:Name>ООО 1С-Архитектор бизнеса</a:Name>
                     <a:PhoneNumbers xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
                        <b:string>8-495-660-10-95</b:string>
                     </a:PhoneNumbers>
                     <a:RegionCode>77</a:RegionCode>
                     <a:Schedule>пн-пт с 10:00 до 18:00</a:Schedule>
                  </a:IdentificationCenter>
                  <a:IdentificationCenterExternalId>3e70b813-4a7c-4d2f-a2ff-f7285326423e</a:IdentificationCenterExternalId>
               </a:ProviderIdentificationCenter>
               <a:ProviderIdentificationCenter>
                  <a:ActivityStatus>
                     <a:Code>1</a:Code>
                     <a:Description>Действующий</a:Description>
                     <a:Name>Active</a:Name>
                  </a:ActivityStatus>
                  <a:IdentificationCenter>
                     <a:Address>127055,77,,,,Образцова,14,,</a:Address>
                     <a:Emails xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
                        <b:string>its-msk@1cgendalf.ru</b:string>
                     </a:Emails>
                     <a:Id>ee453a61-214b-4d39-9066-bb580d553f37</a:Id>
                     <a:Latitude>37.610112</a:Latitude>
                     <a:Longitude>55.78783</a:Longitude>
                     <a:Name>ООО "1С-Гэндальф"</a:Name>
                     <a:PhoneNumbers xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
                        <b:string>(495) 640 23 58</b:string>
                        <b:string>(495) 640-23-59 вн. 4710</b:string>
                     </a:PhoneNumbers>
                     <a:RegionCode>77</a:RegionCode>
                     <a:Schedule>пн-пт 9.30 - 18.00</a:Schedule>
                  </a:IdentificationCenter>
                  <a:IdentificationCenterExternalId>5898d6df-12bb-4135-9b00-b130de15e4b4</a:IdentificationCenterExternalId>
               </a:ProviderIdentificationCenter>
            </a:IdentificationCenters>
         </SearchProviderIdentificationCentersResult>
      </SearchProviderIdentificationCentersResponse>
   </s:Body>
</s:Envelope>
```