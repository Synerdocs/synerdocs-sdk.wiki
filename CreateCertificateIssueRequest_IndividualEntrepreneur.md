Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel">
	<soapenv:Header/>
	<soapenv:Body>
		<syn:CreateCertificateIssueRequest>
			<syn:authToken>b520dabf-4ce5-43b3-94bb-f3ed8408cc66</syn:authToken>
			<syn:boxId>5dc5f4ea60b24769b65c97508beeb8c8@synerdocs.ru</syn:boxId>
			<syn:request>
				<mid:CloudProviderType>
					<mid:Code>1</mid:Code>
				</mid:CloudProviderType>
				<!--Этот идентификатор выдается интегратору по запросу-->
				<mid:IntegrationProjectId>c4365070-df76-4418-a406-df3669ff7080</mid:IntegrationProjectId>
				<mid:Organization>
					<mid:Email>123test@test.test</mid:Email>
					<mid:FullName>Индивидуальный предприниматель Смирнов Виталий Викторович</mid:FullName>
					<mid:Inn>841762975308</mid:Inn>					
					<mid:LegalAddress>
						<mid:Apartment>25</mid:Apartment>
						<mid:Building>а</mid:Building>
						<mid:City>Брянск</mid:City>
						<mid:House>25</mid:House>
						<mid:PostalCode>241000</mid:PostalCode>
						<mid:RegionCode>32</mid:RegionCode>
						<mid:Street>Мира</mid:Street>
					</mid:LegalAddress>
					<!-- На этот номер будут приходить СМС для авторизации -->
					<mid:MobilePhoneNumber>89508328198</mid:MobilePhoneNumber>
					<mid:Ogrn>315765892019934</mid:Ogrn>
					<!-- Значение из перечисления OrganizationType -->
					<mid:OrganizationType>
						<!-- 2 - ИП-->
						<mid:Code>2</mid:Code>
					</mid:OrganizationType>
					<mid:ShortName>ИП Смирнов Виталий Викторович</mid:ShortName>
				</mid:Organization>
				<mid:Representative>
					<mid:BirthDate>23.11.1988</mid:BirthDate>
					<mid:BirthPlace>с. Сигаево Сарапуского района Удмуртской АССР</mid:BirthPlace>
					<mid:Citizenship>RUS</mid:Citizenship>
					<mid:Email>3434@test.test</mid:Email>
					<mid:FullName>
						<mid:FirstName>Смирнов</mid:FirstName>
						<mid:LastName>Виталий</mid:LastName>
						<mid:MiddleName>Викторович</mid:MiddleName>
					</mid:FullName>
					<!-- Значение из перечисления Gender -->
					<mid:Gender>
						<!-- 1 - Мужской -->
						<mid:Code>1</mid:Code>
					</mid:Gender>
					<mid:IdentityDocument>
						<!-- Значение из перечисления IdentityDocumentType -->
						<mid:IdentityDocumentType>
							<!-- 21 - паспорт гражданина РФ -->
							<mid:Code>21</mid:Code>
						</mid:IdentityDocumentType>
						<mid:IssueDate>2009-07-14T00:00:00.0000000</mid:IssueDate>
						<mid:IssuedBy>отделом УФМС России по Удсуртской республике в Октябрьском р-не города Ижевска</mid:IssuedBy>
						<mid:IssuerDepartmentCode>123-009</mid:IssuerDepartmentCode>
						<mid:Number>9405</mid:Number>
						<mid:Series>005763</mid:Series>
					</mid:IdentityDocument>					
					<!-- Значение из перечисления SignQualificationType -->
					<mid:SignQualification>
						<!-- 3 - директор и бухгалтер -->
						<mid:Code>3</mid:Code>
					</mid:SignQualification>
					<mid:Snils>96388490988</mid:Snils>
				</mid:Representative>
				<mid:RequestType>
					<mid:Code>1</mid:Code>
				</mid:RequestType>
			</syn:request>
		</syn:CreateCertificateIssueRequest>
	</soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <CreateCertificateIssueRequestResponse xmlns="http://synerdocs.ru">
         <CreateCertificateIssueRequestResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Result>
               <a:CloudProviderType>
                  <a:Code>1</a:Code>
                  <a:Description>ЗАО "Калуга Астрал"</a:Description>
                  <a:Name>KalugaAstral</a:Name>
               </a:CloudProviderType>
               <a:CloudSubscriberId i:nil="true"/>
               <a:Id>0c500f96-e5e8-4b2c-bedd-cfecf43c633a</a:Id>
               <a:IdentificationCenter i:nil="true"/>
               <a:IntegrationProjectId>77b06457-4312-42e2-b392-13f30684cdc6</a:IntegrationProjectId>
               <a:Organization>
                  <a:ActualAddress i:nil="true"/>
                  <a:Email>123test@test.test</a:Email>
                  <a:FullName>Индивидуальный предприниматель Смирнов Виталий Викторович</a:FullName>
                  <a:Inn>841762975308</a:Inn>
                  <a:Kpp i:nil="true"/>
                  <a:LegalAddress>
                     <a:Apartment>25</a:Apartment>
                     <a:Building>а</a:Building>
                     <a:City>Брянск</a:City>
                     <a:District i:nil="true"/>
                     <a:House>25</a:House>
                     <a:Locality i:nil="true"/>
                     <a:PostalCode>241000</a:PostalCode>
                     <a:RegionCode>32</a:RegionCode>
                     <a:Street>Мира</a:Street>
                  </a:LegalAddress>
                  <a:MobilePhoneNumber>89508328198</a:MobilePhoneNumber>
                  <a:Ogrn>315765892019934</a:Ogrn>
                  <a:OrganizationType>
                     <a:Code>2</a:Code>
                     <a:Description>Индивидуальный предприниматель</a:Description>
                     <a:Name>IndividualEntrepreneur</a:Name>
                  </a:OrganizationType>
                  <a:PhoneNumber i:nil="true"/>
                  <a:ShortName>ИП Смирнов Виталий Викторович</a:ShortName>
               </a:Organization>
               <a:PartnerId>2d180ef1-0d69-4521-b2a6-a397a2d483b7</a:PartnerId>
               <a:Representative>
                  <a:BirthDate>23.11.1988</a:BirthDate>
                  <a:BirthPlace>с. Сигаево Сарапуского района Удмуртской АССР</a:BirthPlace>
                  <a:Citizenship>RUS</a:Citizenship>
                  <a:Email>3434@test.test</a:Email>
                  <a:FullName>
                     <a:FirstName>Смирнов</a:FirstName>
                     <a:LastName>Виталий</a:LastName>
                     <a:MiddleName>Викторович</a:MiddleName>
                  </a:FullName>
                  <a:Gender>
                     <a:Code>1</a:Code>
                     <a:Description>Мужской</a:Description>
                     <a:Name>Male</a:Name>
                  </a:Gender>
                  <a:IdentityDocument>
                     <a:IdentityDocumentType>
                        <a:Code>21</a:Code>
                        <a:Description>Паспорт гражданина РФ</a:Description>
                        <a:Name>RussianCitizenPassport</a:Name>
                     </a:IdentityDocumentType>
                     <a:IssueDate>2009-07-14T00:00:00</a:IssueDate>
                     <a:IssuedBy>отделом УФМС России по Удсуртской республике в Октябрьском р-не города Ижевска</a:IssuedBy>
                     <a:IssuerDepartmentCode>123-009</a:IssuerDepartmentCode>
                     <a:Number>9409</a:Number>
                     <a:Series>005463</a:Series>
                  </a:IdentityDocument>
                  <a:MobilePhoneNumber i:nil="true"/>
                  <a:OrganizationalUnit i:nil="true"/>
                  <a:Position i:nil="true"/>
                  <a:SignQualification>
                     <a:Code>3</a:Code>
                     <a:Description>Директор и бухгалтер</a:Description>
                     <a:Name>DirectorAndAccountant</a:Name>
                  </a:SignQualification>
                  <a:Snils>96388490988</a:Snils>
               </a:Representative>
               <a:RequestType>
                  <a:Code>1</a:Code>
                  <a:Description>Регистрация</a:Description>
                  <a:Name>Registration</a:Name>
               </a:RequestType>
            </a:Result>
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
         </CreateCertificateIssueRequestResult>
      </CreateCertificateIssueRequestResponse>
   </s:Body>
</s:Envelope>
```