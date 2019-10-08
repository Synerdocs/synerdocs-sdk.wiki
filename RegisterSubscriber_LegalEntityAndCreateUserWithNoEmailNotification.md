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
							<mid:AddressId>1</mid:AddressId>
							<mid:AddressLocationType>
								<mid:Code>0</mid:Code>
							</mid:AddressLocationType>
							<mid:RegionCode>18</mid:RegionCode>
							<mid:AddressType>Legal</mid:AddressType>
						</mid:OrganizationAddress>
					</mid:Addresses>
					<mid:ContactAuthType>
						<mid:Code>1</mid:Code>
					</mid:ContactAuthType>
					<mid:Ifns>1834</mid:Ifns>
					<mid:Inn>5659335939</mid:Inn>
					<mid:Kpp>788343953</mid:Kpp>
					<mid:LegalName>Общество с ограниченной ответственностью "Ижица"</mid:LegalName>
					<mid:Name>ООО "Ижица"</mid:Name>
					<mid:Ogrn>1063431267437</mid:Ogrn>
					<mid:OrganizationType>
						<mid:Code>1</mid:Code>
					</mid:OrganizationType>
				</mid:Organization>
				<mid:ServiceReglamentAccepted>true</mid:ServiceReglamentAccepted>
				<mid:Users>
					<mid:UserRegistrationData>
						<mid:Email>petrakov_sa@synerdocs.ru</mid:Email>
						<mid:FirstName>Валентин</mid:FirstName>
						<mid:LastName>Страхолюдов</mid:LastName>
						<mid:Login>FirstLastMidd1le12611</mid:Login>
						<mid:Password>DxB1gma3</mid:Password>
						<mid:Settings>
							<mid:SettingData>
								<mid:SettingType>
									<mid:Code>0</mid:Code>
								</mid:SettingType>
								<mid:Value>
									<mid:ValueText>false</mid:ValueText>
									<mid:ValueType>
										<mid:Code>1</mid:Code>
									</mid:ValueType>
								</mid:Value>
							</mid:SettingData>
							<mid:SettingData>
								<mid:SettingType>
									<mid:Code>1</mid:Code>
								</mid:SettingType>
								<mid:Value>
									<mid:ValueText>false</mid:ValueText>
									<mid:ValueType>
										<mid:Code>1</mid:Code>
									</mid:ValueType>
								</mid:Value>
							</mid:SettingData>
							<mid:SettingData>
								<mid:SettingType>
									<mid:Code>2</mid:Code>
								</mid:SettingType>
								<mid:Value>
									<mid:ValueText>false</mid:ValueText>
									<mid:ValueType>
										<mid:Code>1</mid:Code>
									</mid:ValueType>
								</mid:Value>
							</mid:SettingData>
						</mid:Settings>
					</mid:UserRegistrationData>
				</mid:Users>
			</syn:request>
		</syn:RegisterSubscriber>
	</soapenv:Body>
</soapenv:Envelope>
```

Ответ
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
                              <a:Id>c8c32a21-11da-4f07-9b9f-6d0ae1f5e3cd</a:Id>
                              <a:Kpp>788343953</a:Kpp>
                              <a:Name>Головное подразделение</a:Name>
                              <a:ParentId i:nil="true"/>
                              <a:IsDeleted>false</a:IsDeleted>
                              <a:OrganizationBoxId>29c25c6d4d2844d5a8a31f73c0467670@synerdocs.ru</a:OrganizationBoxId>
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
                        <a:Raw i:nil="true"/>
                        <a:SerialNumber i:nil="true"/>
                        <a:SignatureAlgorithm i:nil="true"/>
                        <a:StartDate>0001-01-01T00:00:00</a:StartDate>
                        <a:Thumbprint i:nil="true"/>
                     </a:Certificate>
                     <a:Id i:nil="true"/>
                     <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                     <a:IsAdmin>false</a:IsAdmin>
                     <a:IsDeleted>false</a:IsDeleted>
                     <a:Organization i:nil="true"/>
                     <a:OrganizationBoxId i:nil="true"/>
                     <a:Position i:nil="true"/>
                     <a:Settings>
                        <a:SettingData>
                           <a:SettingType>
                              <a:Code>0</a:Code>
                              <a:Description>Получение новостей</a:Description>
                              <a:Name>NewsReceive</a:Name>
                           </a:SettingType>
                           <a:Value>
                              <a:ValueText>False</a:ValueText>
                              <a:ValueType>
                                 <a:Code>1</a:Code>
                                 <a:Description>Логический тип</a:Description>
                                 <a:Name>Boolean</a:Name>
                              </a:ValueType>
                           </a:Value>
                        </a:SettingData>
                        <a:SettingData>
                           <a:SettingType>
                              <a:Code>1</a:Code>
                              <a:Description>Получение уведомлений о событиях</a:Description>
                              <a:Name>NotificationReceive</a:Name>
                           </a:SettingType>
                           <a:Value>
                              <a:ValueText>False</a:ValueText>
                              <a:ValueType>
                                 <a:Code>1</a:Code>
                                 <a:Description>Логический тип</a:Description>
                                 <a:Name>Boolean</a:Name>
                              </a:ValueType>
                           </a:Value>
                        </a:SettingData>
                        <a:SettingData>
                           <a:SettingType>
                              <a:Code>2</a:Code>
                              <a:Description>Получение уведомлений о старых документах</a:Description>
                              <a:Name>DocumentsNotificationReceive</a:Name>
                           </a:SettingType>
                           <a:Value>
                              <a:ValueText>False</a:ValueText>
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
                        <a:Email>petrakov_sa@synerdocs.ru</a:Email>
                        <a:FirstName>Валентин</a:FirstName>
                        <a:LastName>Страхолюдов</a:LastName>
                        <a:Login>FirstLastMidd1le12611</a:Login>
                        <a:MiddleName i:nil="true"/>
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
                        <a:AddressId>9218</a:AddressId>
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
                        <a:AddressType>Legal</a:AddressType>
                     </a:OrganizationAddress>
                     <a:OrganizationAddress>
                        <a:AddressId>9219</a:AddressId>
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
                        <a:AddressType>Mailing</a:AddressType>
                     </a:OrganizationAddress>
                  </a:Addresses>
                  <a:Bank i:nil="true"/>
                  <a:Bik i:nil="true"/>
                  <a:BoxAddress>29c25c6d4d2844d5a8a31f73c0467670@synerdocs.ru</a:BoxAddress>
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
                  <a:Ifns>1834</a:Ifns>
                  <a:Inn>5659335939</a:Inn>
                  <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                  <a:IsForeignCompany>false</a:IsForeignCompany>
                  <a:IsJuridical>true</a:IsJuridical>
                  <a:Kpp>788343953</a:Kpp>
                  <a:LastName i:nil="true"/>
                  <a:LegalAddress>
                     <a:AddressId>9218</a:AddressId>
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
                  </a:LegalAddress>
                  <a:LegalForm>ООО</a:LegalForm>
                  <a:LegalName>Общество с ограниченной ответственностью "Ижица"</a:LegalName>
                  <a:MailingAddress>
                     <a:AddressId>9219</a:AddressId>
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
                  </a:MailingAddress>
                  <a:MiddleName i:nil="true"/>
                  <a:Name>ООО "Ижица"</a:Name>
                  <a:Ogrn>1063431267437</a:Ogrn>
                  <a:OperatorCode>2TS</a:OperatorCode>
                  <a:OperatorServiceName i:nil="true"/>
                  <a:OrganizationId>6205</a:OrganizationId>
                  <a:OrganizationStatus>Active</a:OrganizationStatus>
                  <a:OrganizationType>LegalEntity</a:OrganizationType>
                  <a:RoamingPackageRecipientId i:nil="true"/>
                  <a:ServiceCode>29c25c6d-4d28-44d5-a8a3-1f73c0467670</a:ServiceCode>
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