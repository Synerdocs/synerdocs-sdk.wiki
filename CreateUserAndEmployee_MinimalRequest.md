
Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel">
	<soapenv:Header/>
	<soapenv:Body>
		<syn:CreateUserAndEmployee>
			<syn:credentials>
				<mid:AuthToken>f4d942d1-55a2-4ccc-83eb-87f375e7bb62</mid:AuthToken>
				<mid:BoxAddress>972c1daba81d412f8d6c5bbf9706224c@synerdocs.ru</mid:BoxAddress>
			</syn:credentials>
			<syn:request>
				<mid:IsAdmin>true</mid:IsAdmin>
				<mid:Position>Менеджер по продажам</mid:Position>
				<mid:User>
					<mid:Email>ozerok1@testmailx.com</mid:Email>
					<mid:FirstName>Алексей</mid:FirstName>
					<mid:LastName>Озеров</mid:LastName>
					<mid:MiddleName>Викторович</mid:MiddleName>
					<mid:Password>12345678</mid:Password>
				</mid:User>
			</syn:request>
		</syn:CreateUserAndEmployee>
	</soapenv:Body>
</soapenv:Envelope>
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
					<a:Id>0f0cefa9-fd47-40ec-9c7d-0fe9a58e49f8</a:Id>
					<a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
					<a:IsAdmin>true</a:IsAdmin>
					<a:IsDeleted>false</a:IsDeleted>
					<a:Organization>
						<a:Addresses/>
						<a:Bank>"ООО ПЧРБ"</a:Bank>
						<a:Bik>044525300</a:Bik>
						<a:BoxAddress>972c1daba81d412f8d6c5bbf9706224c@synerdocs.ru</a:BoxAddress>
						<a:ContactAuthType>Accept</a:ContactAuthType>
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
						<a:State i:nil="true"/>
						<a:StateRegistrationCert i:nil="true"/>
						<a:Tel>89453131311</a:Tel>
						<a:Version>1076225075306299392</a:Version>
					</a:Organization>
					<a:OrganizationBoxId i:nil="true"/>
					<a:Position>Менеджер по продажам</a:Position>
					<a:Settings/>
					<a:User>
						<a:Comment i:nil="true"/>
						<a:Email>ozerok1@testmailx.com</a:Email>
						<a:FirstName>Алексей</a:FirstName>
						<a:LastName>Озеров</a:LastName>
						<a:Login>5272affd-b27c-4462-8b5a-1414fd90952a</a:Login>
						<a:MiddleName>Викторович</a:MiddleName>
						<a:Phone i:nil="true"/>
						<a:Skype i:nil="true"/>
						<a:Snils i:nil="true"/>
						<a:TimeZone>Russian Standard Time</a:TimeZone>
					</a:User>
				</a:Result>
			</CreateUserAndEmployeeResult>
		</CreateUserAndEmployeeResponse>
	</s:Body>
</s:Envelope>
```