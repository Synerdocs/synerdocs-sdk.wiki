Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetOrganizationListByInnKpp>         
         <syn:authToken>e4e350d4-0558-445c-8185-0d88da123580</syn:authToken>         
         <syn:inn>4977053894</syn:inn>
         <!--Опциональный параметр-->
         <syn:kpp>725045061</syn:kpp>
      </syn:GetOrganizationListByInnKpp>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetOrganizationListByInnKppResponse xmlns="http://synerdocs.ru">
         <GetOrganizationListByInnKppResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Organization>
               <a:Addresses>
                  <a:OrganizationAddress>
                     <a:AddressId>8918</a:AddressId>
                     <a:AddressLocationType i:nil="true"/>
                     <a:Apartment>ПОМЕЩЕНИЕ 4</a:Apartment>
                     <a:Building>СТР 3</a:Building>
                     <a:City>МОСКВА</a:City>
                     <a:CountryCode>643</a:CountryCode>
                     <a:District i:nil="true"/>
                     <a:ForeignStreetAddress i:nil="true"/>
                     <a:House>ДОМ 10</a:House>
                     <a:IsForeign>false</a:IsForeign>
                     <a:Locality i:nil="true"/>
                     <a:PostOfficeBox i:nil="true"/>
                     <a:PostalCode>119019</a:PostalCode>
                     <a:RegionCode>77</a:RegionCode>
                     <a:StateRegistryCode i:nil="true"/>
                     <a:Street>УЛИЦА ВОЗДВИЖЕНКА</a:Street>
                     <a:AddressType>Legal</a:AddressType>
                  </a:OrganizationAddress>
                  <a:OrganizationAddress>
                     <a:AddressId>8919</a:AddressId>
                     <a:AddressLocationType i:nil="true"/>
                     <a:Apartment>ПОМЕЩЕНИЕ 4</a:Apartment>
                     <a:Building>СТР 3</a:Building>
                     <a:City>МОСКВА</a:City>
                     <a:CountryCode>643</a:CountryCode>
                     <a:District i:nil="true"/>
                     <a:ForeignStreetAddress i:nil="true"/>
                     <a:House>ДОМ 10</a:House>
                     <a:IsForeign>false</a:IsForeign>
                     <a:Locality i:nil="true"/>
                     <a:PostOfficeBox i:nil="true"/>
                     <a:PostalCode>119019</a:PostalCode>
                     <a:RegionCode>77</a:RegionCode>
                     <a:StateRegistryCode i:nil="true"/>
                     <a:Street>УЛИЦА ВОЗДВИЖЕНКА</a:Street>
                     <a:AddressType>Mailing</a:AddressType>
                  </a:OrganizationAddress>
               </a:Addresses>
               <a:Bank i:nil="true"/>
               <a:Bik i:nil="true"/>
               <a:BoxAddress>2280698779674c218a25654ae9588595@synerdocs.ru</a:BoxAddress>
               <a:ContactAuthType>Manual</a:ContactAuthType>
               <a:CorrespondentAccount i:nil="true"/>
               <a:CurrentAccount i:nil="true"/>
               <a:EdiSubscriberStatus>
                  <a:Code>0</a:Code>
                  <a:Description>Не зарегистрирована как абонент EDI</a:Description>
                  <a:Name>NotRegistered</a:Name>
               </a:EdiSubscriberStatus>
               <a:ExchangeWithIndividualEnabled>false</a:ExchangeWithIndividualEnabled>
               <a:Fax i:nil="true"/>
               <a:FeatureConfirmReceiptEnabled>false</a:FeatureConfirmReceiptEnabled>
               <a:FirstName i:nil="true"/>
               <a:Ifns>7250</a:Ifns>
               <a:Inn>4977053894</a:Inn>
               <a:InvoiceReglamentAccepted>true</a:InvoiceReglamentAccepted>
               <a:IsForeignCompany>false</a:IsForeignCompany>
               <a:IsJuridical>true</a:IsJuridical>
               <a:Kpp>725045061</a:Kpp>
               <a:LastName i:nil="true"/>
               <a:LegalAddress>
                  <a:AddressId>8918</a:AddressId>
                  <a:AddressLocationType i:nil="true"/>
                  <a:Apartment>ПОМЕЩЕНИЕ 4</a:Apartment>
                  <a:Building>СТР 3</a:Building>
                  <a:City>МОСКВА</a:City>
                  <a:CountryCode>643</a:CountryCode>
                  <a:District i:nil="true"/>
                  <a:ForeignStreetAddress i:nil="true"/>
                  <a:House>ДОМ 10</a:House>
                  <a:IsForeign>false</a:IsForeign>
                  <a:Locality i:nil="true"/>
                  <a:PostOfficeBox i:nil="true"/>
                  <a:PostalCode>119019</a:PostalCode>
                  <a:RegionCode>77</a:RegionCode>
                  <a:StateRegistryCode i:nil="true"/>
                  <a:Street>УЛИЦА ВОЗДВИЖЕНКА</a:Street>
               </a:LegalAddress>
               <a:LegalForm>ООО</a:LegalForm>
               <a:LegalName>ПАО "Лапа"</a:LegalName>
               <a:MailingAddress>
                  <a:AddressId>8919</a:AddressId>
                  <a:AddressLocationType i:nil="true"/>
                  <a:Apartment>ПОМЕЩЕНИЕ 4</a:Apartment>
                  <a:Building>СТР 3</a:Building>
                  <a:City>МОСКВА</a:City>
                  <a:CountryCode>643</a:CountryCode>
                  <a:District i:nil="true"/>
                  <a:ForeignStreetAddress i:nil="true"/>
                  <a:House>ДОМ 10</a:House>
                  <a:IsForeign>false</a:IsForeign>
                  <a:Locality i:nil="true"/>
                  <a:PostOfficeBox i:nil="true"/>
                  <a:PostalCode>119019</a:PostalCode>
                  <a:RegionCode>77</a:RegionCode>
                  <a:StateRegistryCode i:nil="true"/>
                  <a:Street>УЛИЦА ВОЗДВИЖЕНКА</a:Street>
               </a:MailingAddress>
               <a:MiddleName i:nil="true"/>
               <a:Name>ПАО "Лапа"</a:Name>
               <a:Ogrn>1176425809922</a:Ogrn>
               <a:OperatorCode>2TS</a:OperatorCode>
               <a:OperatorServiceName i:nil="true"/>
               <a:OrganizationId>6038</a:OrganizationId>
               <a:OrganizationStatus>Active</a:OrganizationStatus>
               <a:OrganizationType>LegalEntity</a:OrganizationType>
               <a:RoamingPackageRecipientId i:nil="true"/>
               <a:ServiceCode>22806987-7967-4c21-8a25-654ae9588595</a:ServiceCode>
               <a:ServiceReglamentAccepted>true</a:ServiceReglamentAccepted>
               <a:SimpleSignatureRegulationAccepted>false</a:SimpleSignatureRegulationAccepted>
               <a:State i:nil="true"/>
               <a:StateRegistrationCert i:nil="true"/>
               <a:Tel i:nil="true"/>
               <a:Version>0</a:Version>
            </a:Organization>
         </GetOrganizationListByInnKppResult>
      </GetOrganizationListByInnKppResponse>
   </s:Body>
</s:Envelope>
```