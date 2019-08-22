Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:arr="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
	<soapenv:Header/>
	<soapenv:Body>
		<syn:RegisterSubscriber>
			<syn:request>
				<mid:Organization>
					<mid:Addresses>
						<mid:OrganizationAddress>
							<mid:AddressLocationType>
								<mid:Code>0</mid:Code>
							</mid:AddressLocationType>
							<!--Необходимо указать, как минимум, код региона-->
							<mid:RegionCode>18</mid:RegionCode>
							<mid:AddressType>Legal</mid:AddressType>
						</mid:OrganizationAddress>
					</mid:Addresses>
					<mid:ContactAuthType>
						<!--Рекомендуется указать в качестве типа авторизации - принимать все приглашения (код 2)-->
						<mid:Code>2</mid:Code>
					</mid:ContactAuthType>
					<mid:FirstName>Альберт</mid:FirstName>
					<!--ИННН должен быть уникальным в рамках сервиса-->
					<mid:Inn>504498889861</mid:Inn>
					<mid:LastName>Водопьянов</mid:LastName>
					<mid:MiddleName>Викторович</mid:MiddleName>
					<mid:Name>Водопьянов Альберт Викторович</mid:Name>
					<mid:OrganizationType>
						<!--Код 3 - организация типа ФЛ-->
						<mid:Code>3</mid:Code>
					</mid:OrganizationType>
				</mid:Organization>
				<mid:ServiceReglamentAccepted>true</mid:ServiceReglamentAccepted>
				<mid:Users>
					<mid:UserRegistrationData>
						<!--Адрес e-mail должен быть уникальным в рамках сервиса-->
						<mid:Email>vodopyanov_av1@testmail.ru</mid:Email>
						<mid:FirstName>Альберт</mid:FirstName>
						<mid:LastName>Водопьянов</mid:LastName>
						<!--Логин должен быть уникальным в рамках сервиса-->
						<mid:Login>vodopyanov_av1</mid:Login>
						<mid:MiddleName>Викторович</mid:MiddleName>
						<!--Сертификат в кодировке BASE64-->
						<mid:Certificate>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</mid:Certificate>
						<mid:IsAdmin>true</mid:IsAdmin>
						<mid:Password>DxB1gma3</mid:Password>				
					</mid:UserRegistrationData>
				</mid:Users>
			</syn:request>
		</syn:RegisterSubscriber>
	</soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <RegisterSubscriberResponse xmlns="http://synerdocs.ru">
         <RegisterSubscriberResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Code>
               <a:Code>0</a:Code>
               <a:Description>Регистрация прошла успешно</a:Description>
               <a:Name>Success</a:Name>
            </a:Code>
            <a:Result>
               <a:Employees>
                  <a:Employee>
                     <a:AvailableDepartments>
                        <a:AccessToDepartment>
                           <a:Department>
                              <a:AdditionalInfo>Вся организация</a:AdditionalInfo>
                              <a:Code>0</a:Code>
                              <a:Id>e380dd69-0630-4044-abef-4d020dab5231</a:Id>
                              <a:Kpp i:nil="true"/>
                              <a:Name>Головное подразделение</a:Name>
                              <a:ParentId i:nil="true"/>
                              <a:IsDeleted>false</a:IsDeleted>
                              <a:OrganizationBoxId>777b3a48458f489bb4498c3c627c6c39@synerdocs.ru</a:OrganizationBoxId>
                           </a:Department>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:IsEmployee>true</a:IsEmployee>
                           <a:SubElementsAccess>false</a:SubElementsAccess>
                        </a:AccessToDepartment>
                     </a:AvailableDepartments>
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
                        <a:Raw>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</a:Raw>
                        <a:SerialNumber i:nil="true"/>
                        <a:SignatureAlgorithm i:nil="true"/>
                        <a:StartDate>0001-01-01T00:00:00</a:StartDate>
                        <a:Thumbprint i:nil="true"/>
                     </a:Certificate>
                     <a:Id i:nil="true"/>
                     <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                     <a:IsAdmin>true</a:IsAdmin>
                     <a:IsDeleted>false</a:IsDeleted>
                     <a:Organization i:nil="true"/>
                     <a:OrganizationBoxId i:nil="true"/>
                     <a:Position i:nil="true"/>
                     <a:Settings i:nil="true"/>
                     <a:User>
                        <a:Comment i:nil="true"/>
                        <a:Email>vodopyanov_av1@testmail.ru</a:Email>
                        <a:FirstName>Альберт</a:FirstName>
                        <a:LastName>Водопьянов</a:LastName>
                        <a:Login>vodopyanov_av1</a:Login>
                        <a:MiddleName>Викторович</a:MiddleName>
                        <a:Phone i:nil="true"/>
                        <a:Skype i:nil="true"/>
                        <a:Snils i:nil="true"/>
                        <a:TimeZone>Russian Standard Time</a:TimeZone>
                     </a:User>
                  </a:Employee>
               </a:Employees>
               <a:Organization>
                  <a:Addresses>
                     <a:OrganizationAddress>
                        <a:AddressId>9012</a:AddressId>
                        <a:AddressLocationType i:nil="true"/>
                        <a:Apartment i:nil="true"/>
                        <a:Building i:nil="true"/>
                        <a:City i:nil="true"/>
                        <a:CountryCode>643</a:CountryCode>
                        <a:District i:nil="true"/>
                        <a:ForeignStreetAddress i:nil="true"/>
                        <a:House i:nil="true"/>
                        <a:IsForeign>false</a:IsForeign>
                        <a:Locality i:nil="true"/>
                        <a:PostOfficeBox i:nil="true"/>
                        <a:PostalCode i:nil="true"/>
                        <a:RegionCode>18</a:RegionCode>
                        <a:StateRegistryCode i:nil="true"/>
                        <a:Street i:nil="true"/>
                        <a:AddressType>Registration</a:AddressType>
                     </a:OrganizationAddress>
                  </a:Addresses>
                  <a:Bank i:nil="true"/>
                  <a:Bik i:nil="true"/>
                  <a:BoxAddress>777b3a48458f489bb4498c3c627c6c39@synerdocs.ru</a:BoxAddress>
                  <a:ContactAuthType>Accept</a:ContactAuthType>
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
                  <a:FirstName>Альберт</a:FirstName>
                  <a:Ifns i:nil="true"/>
                  <a:Inn>504498889861</a:Inn>
                  <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                  <a:IsForeignCompany>false</a:IsForeignCompany>
                  <a:IsJuridical>false</a:IsJuridical>
                  <a:Kpp i:nil="true"/>
                  <a:LastName>Водопьянов</a:LastName>
                  <a:LegalAddress i:nil="true"/>
                  <a:LegalForm i:nil="true"/>
                  <a:LegalName i:nil="true"/>
                  <a:MailingAddress i:nil="true"/>
                  <a:MiddleName>Викторович</a:MiddleName>
                  <a:Name>Водопьянов Альберт Викторович</a:Name>
                  <a:Ogrn i:nil="true"/>
                  <a:OperatorCode>2TS</a:OperatorCode>
                  <a:OperatorServiceName i:nil="true"/>
                  <a:OrganizationId>6087</a:OrganizationId>
                  <a:OrganizationStatus>Active</a:OrganizationStatus>
                  <a:OrganizationType>Individual</a:OrganizationType>
                  <a:RoamingPackageRecipientId i:nil="true"/>
                  <a:ServiceCode>777b3a48-458f-489b-b449-8c3c627c6c39</a:ServiceCode>
                  <a:ServiceReglamentAccepted>true</a:ServiceReglamentAccepted>
                  <a:SimpleSignatureRegulationAccepted>false</a:SimpleSignatureRegulationAccepted>
                  <a:State i:nil="true"/>
                  <a:StateRegistrationCert i:nil="true"/>
                  <a:Tel i:nil="true"/>
                  <a:Version>0</a:Version>
               </a:Organization>
            </a:Result>
            <a:ValidationResult i:nil="true"/>
         </RegisterSubscriberResult>
      </RegisterSubscriberResponse>
   </s:Body>
</s:Envelope>
```