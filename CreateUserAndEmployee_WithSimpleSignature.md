Запрос:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header/>
  <s:Body>
    <CreateUserAndEmployee xmlns="http://synerdocs.ru">
      <credentials xmlns:d4p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
        <d4p1:AuthToken>5b2938c2-f5b0-40c2-b52a-2057c3146605</d4p1:AuthToken>
        <d4p1:BoxAddress>972c1daba81d412f8d6c5bbf9706224c@synerdocs.ru</d4p1:BoxAddress>
      </credentials>
      <request xmlns:d4p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
        <d4p1:CertificateRaw></d4p1:CertificateRaw>
        <!--ИД родительское подразделение сотрудника. Обязательно для указания-->
        <d4p1:DepartmentId>45111126-1611-4c04-a889-e8d4246daf38</d4p1:DepartmentId>
        <d4p1:IsAdmin>false</d4p1:IsAdmin>
        <d4p1:Position>Заведующий складом</d4p1:Position>
        <!--Массив настроек-->
        <d4p1:Settings>
          <d4p1:SettingData>
             <!--Тип настройки-->
            <d4p1:SettingType>
              <!--16 - возможность использования простой ЭП-->
              <d4p1:Code>16</d4p1:Code>
            </d4p1:SettingType>
            <d4p1:Value>
              <!--Значение настройки-->
              <d4p1:ValueText>true</d4p1:ValueText>
              <!--Тип значения настройки-->
              <d4p1:ValueType>
                <!--1 - boolean-->
                <d4p1:Code>1</d4p1:Code> 
              </d4p1:ValueType>
            </d4p1:Value>
          </d4p1:SettingData>
        </d4p1:Settings>
        <d4p1:User>
          <d4p1:Email>ivanov_s@pao_ozernyi.test</d4p1:Email> 
          <d4p1:FirstName>Сергей</d4p1:FirstName>
          <d4p1:LastName>Иванов</d4p1:LastName>
          <d4p1:MiddleName>Викторович</d4p1:MiddleName>
          <!--Номер телефона и СНИСЛ, обязательны при активации возможности использования простой ЭП-->
          <d4p1:Phone>89508328195</d4p1:Phone>
          <d4p1:Snils>60904573992</d4p1:Snils> 
          <d4p1:Password>qwerty123</d4p1:Password>
        </d4p1:User>
      </request>
    </CreateUserAndEmployee>
  </s:Body>
</s:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <CreateUserAndEmployeeResponse xmlns="http://synerdocs.ru">
         <CreateUserAndEmployeeResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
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
            <a:Result>
               <a:AvailableDepartments i:nil="true"/>
               <a:Certificate>
                  <a:CertificateId>0</a:CertificateId>
                  <a:ExpiryDate>0001-01-01T00:00:00</a:ExpiryDate>
                  <a:IsTest>false</a:IsTest>
                  <a:IssuerName i:nil="true"/>
                  <a:LegalPerson i:nil="true"/>
                  <a:Login i:nil="true"/>
                  <a:OrganizationId>0</a:OrganizationId>
                  <a:PublicKey i:nil="true"/>
                  <a:QualifiedCertificate>false</a:QualifiedCertificate>
                  <a:Raw i:nil="true"/>
                  <a:SerialNumber i:nil="true"/>
                  <a:SignatureAlgorithm i:nil="true"/>
                  <a:StartDate>0001-01-01T00:00:00</a:StartDate>
                  <a:Thumbprint i:nil="true"/>
               </a:Certificate>
               <a:Id>8438b0e8-406a-49c7-acd8-3b0f64ab782e</a:Id>
               <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
               <a:IsAdmin>false</a:IsAdmin>
               <a:IsDeleted>false</a:IsDeleted>
               <a:Organization>
                  <a:Addresses/>
                  <a:Bank>"ООО ПЧРБ"</a:Bank>
                  <a:Bik>044525300</a:Bik>
                  <a:BoxAddress>972c1daba81d412f8d6c5bbf9706224c@synerdocs.ru</a:BoxAddress>
                  <a:ContactAuthType>Manual</a:ContactAuthType>
                  <a:CorrespondentAccount>30101810600000000311</a:CorrespondentAccount>
                  <a:CurrentAccount>30101810400000000456</a:CurrentAccount>
                  <a:EdiSubscriberStatus>
                     <a:Code>0</a:Code>
                     <a:Description>Не зарегистрирована как абонент EDI</a:Description>
                     <a:Name>NotRegistered</a:Name>
                  </a:EdiSubscriberStatus>
                  <a:ExchangeWithIndividualEnabled>false</a:ExchangeWithIndividualEnabled>
                  <a:Fax>89453131312</a:Fax>
                  <a:FeatureConfirmReceiptEnabled>false</a:FeatureConfirmReceiptEnabled>
                  <a:FirstName i:nil="true"/>
                  <a:Ifns>3221</a:Ifns>
                  <a:Inn>3221399519</a:Inn>
                  <a:InvoiceReglamentAccepted>true</a:InvoiceReglamentAccepted>
                  <a:IsForeignCompany>false</a:IsForeignCompany>
                  <a:IsJuridical>true</a:IsJuridical>
                  <a:Kpp>322101001</a:Kpp>
                  <a:LastName i:nil="true"/>
                  <a:LegalAddress i:nil="true"/>
                  <a:LegalForm>ООО</a:LegalForm>
                  <a:LegalName>ПАО Озерный</a:LegalName>
                  <a:MailingAddress i:nil="true"/>
                  <a:MiddleName i:nil="true"/>
                  <a:Name>ПАО Озерный</a:Name>
                  <a:Ogrn>1013221399517</a:Ogrn>
                  <a:OperatorCode>2TS</a:OperatorCode>
                  <a:OperatorServiceName i:nil="true"/>
                  <a:OrganizationId>1478</a:OrganizationId>
                  <a:OrganizationStatus>Active</a:OrganizationStatus>
                  <a:OrganizationType>LegalEntity</a:OrganizationType>
                  <a:RoamingPackageRecipientId i:nil="true"/>
                  <a:ServiceCode>972c1daba81d412f8d6c5bbf9706224c</a:ServiceCode>
                  <a:ServiceReglamentAccepted>true</a:ServiceReglamentAccepted>
                  <a:SimpleSignatureRegulationAccepted>true</a:SimpleSignatureRegulationAccepted>
                  <a:State i:nil="true"/>
                  <a:StateRegistrationCert i:nil="true"/>
                  <a:Tel>89453131311</a:Tel>
                  <a:Version>2840818096879435776</a:Version>
               </a:Organization>
               <a:OrganizationBoxId i:nil="true"/>
               <a:Position>Заведующий складом</a:Position>
               <a:Settings>
                  <a:SettingData>
                     <a:SettingType>
                        <a:Code>16</a:Code>
                        <a:Description>Возможность использования простой ЭП</a:Description>
                        <a:Name>SimpleSignature</a:Name>
                     </a:SettingType>
                     <a:Value>
                        <a:ValueText>True</a:ValueText>
                        <a:ValueType>
                           <a:Code>1</a:Code>
                           <a:Description>Логический тип</a:Description>
                           <a:Name>Boolean</a:Name>
                        </a:ValueType>
                     </a:Value>
                  </a:SettingData>
               </a:Settings>
               <a:User>
                  <a:Comment i:nil="true"/>
                  <a:Email>ivanov_s@pao_ozernyi.test</a:Email>
                  <a:FirstName>Сергей</a:FirstName>
                  <a:LastName>Иванов</a:LastName>
                  <a:Login>3bfdfd88-fde5-43bf-81bb-37710641eeb6</a:Login>
                  <a:MiddleName>Викторович</a:MiddleName>
                  <a:Phone>89508328195</a:Phone>
                  <a:Skype i:nil="true"/>
                  <a:Snils>60904573992</a:Snils>
                  <a:TimeZone>Russian Standard Time</a:TimeZone>
               </a:User>
            </a:Result>
         </CreateUserAndEmployeeResult>
      </CreateUserAndEmployeeResponse>
   </s:Body>
</s:Envelope>
```