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
							<!--Тип записи адреса. Для адреса в РФ указываем '0'-->
							<mid:AddressLocationType>
								<mid:Code>0</mid:Code>
							</mid:AddressLocationType>
			                    <mid:Apartment>85</mid:Apartment>
			                    <mid:Building>55</mid:Building>
			                    <mid:City>Ижевск</mid:City>
			            		<mid:PostalCode>426000</mid:PostalCode>
							<mid:RegionCode>18</mid:RegionCode>
	                    	     <mid:Street>пр. Мира</mid:Street>		   						
							<!--Тип адреса. Для юридического адреса указываем 'Legal'-->
							<mid:AddressType>Legal</mid:AddressType>
						</mid:OrganizationAddress>
					</mid:Addresses>			
					<!--Тип авторизации контрагентов. Для автоматического принятия всех приглашений указываем '2'-->
					<mid:ContactAuthType>
						<mid:Code>2</mid:Code>
					</mid:ContactAuthType>
					<mid:Ifns>8888</mid:Ifns>
					<mid:Inn>9217553504</mid:Inn>
					<mid:Kpp>757644194</mid:Kpp>
					<mid:LegalName>Общество с ограниченной ответственностью "Первая организация"</mid:LegalName>
					<mid:Name>ООО "Первая организация"</mid:Name>
					<mid:Ogrn>1065793377165</mid:Ogrn>					
					<!--Тип организации. Для юридического адреса указываем '1'-->
					<mid:OrganizationType>
						<mid:Code>1</mid:Code>
					</mid:OrganizationType>
				</mid:Organization>
            		<mid:PromoCodes>
               		<arr:string>FREE50</arr:string>
            		</mid:PromoCodes>
				<!--Признак принятия регламента ЭДО-->
				<mid:ServiceReglamentAccepted>true</mid:ServiceReglamentAccepted>
				<mid:Users>
					<mid:UserRegistrationData>
						<mid:Email>pervinov_gn@synerdocs.ru</mid:Email>
						<mid:FirstName>Геннадий</mid:FirstName>
						<mid:LastName>Первинов</mid:LastName>
						<mid:Login>Pervinov12345678</mid:Login>
						<mid:MiddleName>Михайлович</mid:MiddleName>
						<!--Файл сертификата в кодировке BASE64-->
						<mid:Certificate>MIILRjCCCrCgAwIBAgIHBy0wfPps1jAMBggqhQMHAQEDAwUAMIICWTEYMBYGBSqFA2QBEg0xMDMx
ODAxOTYyMDkyMVkwVwYDVQQLHlAEHgRCBDQENQQ7ACAEPAQ1BDYEOgQ+BEAEPwQ+BEAEMARCBDgE
MgQ9BD4EMwQ+ACAENAQ+BDoEQwQ8BDUEPQRCBD4EPgQxBD4EQAQ+BEIEMDFHMEUGA1UECR4+BDMA
LgAgBBgENgQ1BDIEQQQ6ACwAIAQ/BDUEQAAuACAEIQQ1BDIENQRABD0ESwQ5ACwAIAQ0AC4AIAA2
ADExFTATBgNVBAceDAQYBDYENQQyBEEEOjE5MDcGA1UECB4wADEAOAAgBCMENAQ8BEMEQARCBEEE
OgQwBE8AIARABDUEQQQ/BEMEMQQ7BDgEOgQwMQswCQYDVQQGEwJSVTEjMCEGCSqGSIb3DQEJARYU
c3VwcG9ydEBzeW5lcmRvY3MucnUxGTAXBgNVBCoeEAAyADAAMQAyAC0ANQAxADIxNTAzBgNVBAQe
LAQjBCYAIAAyACAEEwQjBCYAIABEAGUAdgAgAFMAeQBuAGUAcgBkAG8AYwBzMTswOQYJKoZIhvcN
AQkCHiwAMAAwADEAOAAzADUAMAA1ADYAOAAwADkALwAxADgAMwA1ADAANQA2ADgAMDEaMBgGCCqF
AwOBAwEBEgwwMDE4MzUwNTY4MDkxITAfBgNVBAoeGAQeBB4EHgAgBBQEGAQgBBUEGgQiBCMEHDFH
MEUGA1UEAx4+BCMEJgAgADIAIAQTBCMEJgAgAEQAZQB2ACAAUwB5AG4AZQByAGQAbwBjAHMAIAAy
ADAAMQAyAC0ANQAxADIwHhcNMjAwMTExMDczODMyWhcNMzAwMTExMDczODMyWjCCAlwxFjAUBgUq
hQNkAxILMzIyOTE4Mjc2NzMxGDAWBgUqhQNkARINMTA2NTc5MzM3NzE2NTEZMBcGA1UEDB4QBBQE
OARABDUEOgRCBD4EQDEZMBcGA1UECx4QBB4EQQQ9BD4EMgQ9BD4ENTFRME8GA1UECR5IADQAMgA2
ADAAMAAwACwAIAQzAC4AIAQYBDYENQQyBEEEOgAgBD8EQAAuACAEHAQ4BEAEMAAgADUANQAgBDoE
MgAuACAAOAA1MRUwEwYDVQQHHgwEGAQ2BDUEMgRBBDoxOTA3BgNVBAgeMAAxADgAIAQjBDQEPARD
BEAEQgRBBDoEMARPACAEQAQ1BEEEPwRDBDEEOwQ4BDoEMDELMAkGA1UEBhMCUlUxIzAhBgkqhkiG
9w0BCQEWFHRlc3QwMDAxQHRlc3RtYWlsLnJ1MS8wLQYDVQQqHiYEEwQ1BD0EPQQwBDQEOAQ5ACAE
HAQ4BEUEMAQ5BDsEPgQyBDgERzEbMBkGA1UEBB4SBB8ENQRABDIEOAQ9BD4EMgAgMTcwNQYJKoZI
hvcNAQkCHigAOQAyADEANwA1ADUAMwA1ADAANAAvADcANQA3ADYANAA0ADEAOQA0MRowGAYIKoUD
A4EDAQESDDAwOTIxNzU1MzUwNDE1MDMGA1UECh4sBB4EHgQeACAEHwQ1BEAEMgQwBE8AIAQ+BEAE
MwQwBD0EOAQ3BDAERgQ4BE8xQTA/BgNVBAMeOAQfBDUEQAQyBDgEPQQ+BDIAIAQTBDUEPQQ9BDAE
NAQ4BDkAIAQcBDgERQQwBDkEOwQ+BDIEOARHMIGqMCEGCCqFAwcBAQECMBUGCSqFAwcBAgECAQYI
KoUDBwEBAgMDgYQABIGAJziT2VhNU8TQOMALDYYnKV0/gK8bdbSo5k2VbxCNl4RRzx3TSeCSQBc0
kxCAfRx5hWrvlxCtkoqykf2zj3gO4XFnF6chZ8MI3q//v1R/loLYMwmoiLIlA07/0TbjW8SHEluB
v87RToOAtBwIJ/9OWlVpMlPIsl7gM2EcSOVnYKWjggUGMIIFAjAOBgNVHQ8BAf8EBAMCBPAwHAYJ
KoZIhvcNAQkPAQH/BAwwCjAIBgYqhQMCAhUwLwYDVR0lBCgwJgYIKwYBBQUHAwIGCCsGAQUFBwME
BgcqhQMCJwEBBgcqhQMCAiIGMFsGA1UdIARUMFIwCQYHKoUDAwhkATAKBggqhQMDCGQBAjAKBggq
hQMDCGQBBDAKBggqhQMDCGQBDDAKBggqhQMDCGQBDTALBgkqhQMDAmRBDQswCAYGKoUDZHEBMCsG
A1UdEAQkMCKADzIwMjAwMTExMDczODMyWoEPMjAzMDAxMTEwNzM4MzJaMGMGBSqFA2RwBFowWAwU
U3luZXJkb2NzLlBLSS5TaWduZXIMEFN5bmVyZG9jcy5QS0kuQ0EMFtC+0YLRgdGD0YLRgdGC0LLR
g9C10YIMFtC+0YLRgdGD0YLRgdGC0LLRg9C10YIwCQYDVR0TBAIwADA0BgUqhQNkbwQrDCnQmtGA
0LjQv9GC0L7Qn9GA0L4gQ1NQICjQstC10YDRgdC40Y8gNC4wKTBBBgNVHR8EOjA4MDagNKAyhjBo
dHRwOi8vb3J0c3ZtLmNvbXAubnBvOjg4L2NybC9DQS0wMi0yMDEyLTUxMi5jcmwwegYIKwYBBQUH
AQEEbjBsMDwGCCsGAQUFBzAChjBodHRwOi8vb3J0c3ZtLmNvbXAubnBvOjg4L2NydC9DQS0wMi0y
MDEyLTUxMi5jcnQwLAYIKwYBBQUHMAGGIGh0dHA6Ly9jYS5zeW5lcmRvY3MucnUvb2NzcC9vY3Nw
MIICkQYDVR0jBIICiDCCAoSAFHwJj05+xKf0ogPFvJejRMvv146roYICYaSCAl0wggJZMRgwFgYF
KoUDZAESDTEwMzE4MDE5NjIwOTIxWTBXBgNVBAseUAQeBEIENAQ1BDsAIAQ8BDUENgQ6BD4EQAQ/
BD4EQAQwBEIEOAQyBD0EPgQzBD4AIAQ0BD4EOgRDBDwENQQ9BEIEPgQ+BDEEPgRABD4EQgQwMUcw
RQYDVQQJHj4EMwAuACAEGAQ2BDUEMgRBBDoALAAgBD8ENQRAAC4AIAQhBDUEMgQ1BEAEPQRLBDkA
LAAgBDQALgAgADYAMTEVMBMGA1UEBx4MBBgENgQ1BDIEQQQ6MTkwNwYDVQQIHjAAMQA4ACAEIwQ0
BDwEQwRABEIEQQQ6BDAETwAgBEAENQRBBD8EQwQxBDsEOAQ6BDAxCzAJBgNVBAYTAlJVMSMwIQYJ
KoZIhvcNAQkBFhRzdXBwb3J0QHN5bmVyZG9jcy5ydTEZMBcGA1UEKh4QADIAMAAxADIALQA1ADEA
MjE1MDMGA1UEBB4sBCMEJgAgADEAIAQTBCMEJgAgAEQAZQB2ACAAUwB5AG4AZQByAGQAbwBjAHMx
OzA5BgkqhkiG9w0BCQIeLAAwADAAMQA4ADMANQAwADUANgA4ADAAOQAvADEAOAAzADUAMAA1ADYA
OAAwMRowGAYIKoUDA4EDAQESDDAwMTgzNTA1NjgwOTEhMB8GA1UECh4YBB4EHgQeACAEFAQYBCAE
FQQaBCIEIwQcMUcwRQYDVQQDHj4EIwQmACAAMQAgBBMEIwQmACAARABlAHYAIABTAHkAbgBlAHIA
ZABvAGMAcwAgADIAMAAxADIALQA1ADEAMoIHByt2CiPcAzAdBgNVHQ4EFgQU+RX3va2U+aEsBrJI
qEzt3cQ83nQwDAYIKoUDBwEBAwMFAAOBgQB6vDHEztSEIwAmbGZEDXM4G7b4O1fI8C4gwwkuTvrh
5bbFvhok5YRyPMIAr0hjNVqa/DQyBmMXbZ+gZ5vwRUFC8CQ9tMfhP2td9OiZbIeEGKky1A1VSLkF
TZWNeGNt8OVfCqO8H9y94Z/4UYxWKMS546cur5JiTeNI3IleafnBgA==</mid:Certificate>						
						<mid:IsAdmin>true</mid:IsAdmin>						
						<mid:Password>12345678</mid:Password>
						<!--Полный перечень настроек можно посмотреть в описании API-->
						<mid:Settings>
							<mid:SettingData>
								<mid:SettingType>
									<!--Получение новостей-->
									<mid:Code>0</mid:Code>
								</mid:SettingType>
								<mid:Value>
									<!--Значение настройки-->
									<mid:ValueText>false</mid:ValueText>
									<mid:ValueType>
                      						<!--Тип значения настройки. для Boolean указываем '1'-->
										<mid:Code>1</mid:Code>
									</mid:ValueType>
								</mid:Value>
							</mid:SettingData>							
							<mid:SettingData>
								<mid:SettingType>
									<!--Получение уведомлений о событиях-->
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
									<!--Получение уведомлений о старых документах-->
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
                              <a:Id>f44f46a3-7737-4190-b737-6f5e4da7cf92</a:Id>
                              <a:Kpp>757644194</a:Kpp>
                              <a:Name>Головное подразделение</a:Name>
                              <a:ParentId i:nil="true"/>
                              <a:IsDeleted>false</a:IsDeleted>
                              <a:OrganizationBoxId>638868f165994c6486b4994b7cd8f4f0@synerdocs.ru</a:OrganizationBoxId>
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
                        <a:Raw>MIILRjCCCrCgAwIBAgIHBy0wfPps1jAMBggqhQMHAQEDAwUAMIICWTEYMBYGBSqFA2QBEg0xMDMxODAxOTYyMDkyMVkwVwYDVQQLHlAEHgRCBDQENQQ7ACAEPAQ1BDYEOgQ+BEAEPwQ+BEAEMARCBDgEMgQ9BD4EMwQ+ACAENAQ+BDoEQwQ8BDUEPQRCBD4EPgQxBD4EQAQ+BEIEMDFHMEUGA1UECR4+BDMALgAgBBgENgQ1BDIEQQQ6ACwAIAQ/BDUEQAAuACAEIQQ1BDIENQRABD0ESwQ5ACwAIAQ0AC4AIAA2ADExFTATBgNVBAceDAQYBDYENQQyBEEEOjE5MDcGA1UECB4wADEAOAAgBCMENAQ8BEMEQARCBEEEOgQwBE8AIARABDUEQQQ/BEMEMQQ7BDgEOgQwMQswCQYDVQQGEwJSVTEjMCEGCSqGSIb3DQEJARYUc3VwcG9ydEBzeW5lcmRvY3MucnUxGTAXBgNVBCoeEAAyADAAMQAyAC0ANQAxADIxNTAzBgNVBAQeLAQjBCYAIAAyACAEEwQjBCYAIABEAGUAdgAgAFMAeQBuAGUAcgBkAG8AYwBzMTswOQYJKoZIhvcNAQkCHiwAMAAwADEAOAAzADUAMAA1ADYAOAAwADkALwAxADgAMwA1ADAANQA2ADgAMDEaMBgGCCqFAwOBAwEBEgwwMDE4MzUwNTY4MDkxITAfBgNVBAoeGAQeBB4EHgAgBBQEGAQgBBUEGgQiBCMEHDFHMEUGA1UEAx4+BCMEJgAgADIAIAQTBCMEJgAgAEQAZQB2ACAAUwB5AG4AZQByAGQAbwBjAHMAIAAyADAAMQAyAC0ANQAxADIwHhcNMjAwMTExMDczODMyWhcNMzAwMTExMDczODMyWjCCAlwxFjAUBgUqhQNkAxILMzIyOTE4Mjc2NzMxGDAWBgUqhQNkARINMTA2NTc5MzM3NzE2NTEZMBcGA1UEDB4QBBQEOARABDUEOgRCBD4EQDEZMBcGA1UECx4QBB4EQQQ9BD4EMgQ9BD4ENTFRME8GA1UECR5IADQAMgA2ADAAMAAwACwAIAQzAC4AIAQYBDYENQQyBEEEOgAgBD8EQAAuACAEHAQ4BEAEMAAgADUANQAgBDoEMgAuACAAOAA1MRUwEwYDVQQHHgwEGAQ2BDUEMgRBBDoxOTA3BgNVBAgeMAAxADgAIAQjBDQEPARDBEAEQgRBBDoEMARPACAEQAQ1BEEEPwRDBDEEOwQ4BDoEMDELMAkGA1UEBhMCUlUxIzAhBgkqhkiG9w0BCQEWFHRlc3QwMDAxQHRlc3RtYWlsLnJ1MS8wLQYDVQQqHiYEEwQ1BD0EPQQwBDQEOAQ5ACAEHAQ4BEUEMAQ5BDsEPgQyBDgERzEbMBkGA1UEBB4SBB8ENQRABDIEOAQ9BD4EMgAgMTcwNQYJKoZIhvcNAQkCHigAOQAyADEANwA1ADUAMwA1ADAANAAvADcANQA3ADYANAA0ADEAOQA0MRowGAYIKoUDA4EDAQESDDAwOTIxNzU1MzUwNDE1MDMGA1UECh4sBB4EHgQeACAEHwQ1BEAEMgQwBE8AIAQ+BEAEMwQwBD0EOAQ3BDAERgQ4BE8xQTA/BgNVBAMeOAQfBDUEQAQyBDgEPQQ+BDIAIAQTBDUEPQQ9BDAENAQ4BDkAIAQcBDgERQQwBDkEOwQ+BDIEOARHMIGqMCEGCCqFAwcBAQECMBUGCSqFAwcBAgECAQYIKoUDBwEBAgMDgYQABIGAJziT2VhNU8TQOMALDYYnKV0/gK8bdbSo5k2VbxCNl4RRzx3TSeCSQBc0kxCAfRx5hWrvlxCtkoqykf2zj3gO4XFnF6chZ8MI3q//v1R/loLYMwmoiLIlA07/0TbjW8SHEluBv87RToOAtBwIJ/9OWlVpMlPIsl7gM2EcSOVnYKWjggUGMIIFAjAOBgNVHQ8BAf8EBAMCBPAwHAYJKoZIhvcNAQkPAQH/BAwwCjAIBgYqhQMCAhUwLwYDVR0lBCgwJgYIKwYBBQUHAwIGCCsGAQUFBwMEBgcqhQMCJwEBBgcqhQMCAiIGMFsGA1UdIARUMFIwCQYHKoUDAwhkATAKBggqhQMDCGQBAjAKBggqhQMDCGQBBDAKBggqhQMDCGQBDDAKBggqhQMDCGQBDTALBgkqhQMDAmRBDQswCAYGKoUDZHEBMCsGA1UdEAQkMCKADzIwMjAwMTExMDczODMyWoEPMjAzMDAxMTEwNzM4MzJaMGMGBSqFA2RwBFowWAwUU3luZXJkb2NzLlBLSS5TaWduZXIMEFN5bmVyZG9jcy5QS0kuQ0EMFtC+0YLRgdGD0YLRgdGC0LLRg9C10YIMFtC+0YLRgdGD0YLRgdGC0LLRg9C10YIwCQYDVR0TBAIwADA0BgUqhQNkbwQrDCnQmtGA0LjQv9GC0L7Qn9GA0L4gQ1NQICjQstC10YDRgdC40Y8gNC4wKTBBBgNVHR8EOjA4MDagNKAyhjBodHRwOi8vb3J0c3ZtLmNvbXAubnBvOjg4L2NybC9DQS0wMi0yMDEyLTUxMi5jcmwwegYIKwYBBQUHAQEEbjBsMDwGCCsGAQUFBzAChjBodHRwOi8vb3J0c3ZtLmNvbXAubnBvOjg4L2NydC9DQS0wMi0yMDEyLTUxMi5jcnQwLAYIKwYBBQUHMAGGIGh0dHA6Ly9jYS5zeW5lcmRvY3MucnUvb2NzcC9vY3NwMIICkQYDVR0jBIICiDCCAoSAFHwJj05+xKf0ogPFvJejRMvv146roYICYaSCAl0wggJZMRgwFgYFKoUDZAESDTEwMzE4MDE5NjIwOTIxWTBXBgNVBAseUAQeBEIENAQ1BDsAIAQ8BDUENgQ6BD4EQAQ/BD4EQAQwBEIEOAQyBD0EPgQzBD4AIAQ0BD4EOgRDBDwENQQ9BEIEPgQ+BDEEPgRABD4EQgQwMUcwRQYDVQQJHj4EMwAuACAEGAQ2BDUEMgRBBDoALAAgBD8ENQRAAC4AIAQhBDUEMgQ1BEAEPQRLBDkALAAgBDQALgAgADYAMTEVMBMGA1UEBx4MBBgENgQ1BDIEQQQ6MTkwNwYDVQQIHjAAMQA4ACAEIwQ0BDwEQwRABEIEQQQ6BDAETwAgBEAENQRBBD8EQwQxBDsEOAQ6BDAxCzAJBgNVBAYTAlJVMSMwIQYJKoZIhvcNAQkBFhRzdXBwb3J0QHN5bmVyZG9jcy5ydTEZMBcGA1UEKh4QADIAMAAxADIALQA1ADEAMjE1MDMGA1UEBB4sBCMEJgAgADEAIAQTBCMEJgAgAEQAZQB2ACAAUwB5AG4AZQByAGQAbwBjAHMxOzA5BgkqhkiG9w0BCQIeLAAwADAAMQA4ADMANQAwADUANgA4ADAAOQAvADEAOAAzADUAMAA1ADYAOAAwMRowGAYIKoUDA4EDAQESDDAwMTgzNTA1NjgwOTEhMB8GA1UECh4YBB4EHgQeACAEFAQYBCAEFQQaBCIEIwQcMUcwRQYDVQQDHj4EIwQmACAAMQAgBBMEIwQmACAARABlAHYAIABTAHkAbgBlAHIAZABvAGMAcwAgADIAMAAxADIALQA1ADEAMoIHByt2CiPcAzAdBgNVHQ4EFgQU+RX3va2U+aEsBrJIqEzt3cQ83nQwDAYIKoUDBwEBAwMFAAOBgQB6vDHEztSEIwAmbGZEDXM4G7b4O1fI8C4gwwkuTvrh5bbFvhok5YRyPMIAr0hjNVqa/DQyBmMXbZ+gZ5vwRUFC8CQ9tMfhP2td9OiZbIeEGKky1A1VSLkFTZWNeGNt8OVfCqO8H9y94Z/4UYxWKMS546cur5JiTeNI3IleafnBgA==</a:Raw>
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
                        <a:Email>pervinov_gn@synerdocs.ru</a:Email>
                        <a:FirstName>Геннадий</a:FirstName>
                        <a:LastName>Первинов</a:LastName>
                        <a:Login>Pervinov12345678</a:Login>
                        <a:MiddleName>Михайлович</a:MiddleName>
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
                        <a:AddressId>9505</a:AddressId>
                        <a:AddressLocationType i:nil="true"/>
                        <a:Apartment>85</a:Apartment>
                        <a:Building>55</a:Building>
                        <a:City>Ижевск</a:City>
                        <a:CountryCode>643</a:CountryCode>
                        <a:District i:nil="true"/>
                        <a:ForeignStreetAddress i:nil="true"/>
                        <a:House i:nil="true"/>
                        <a:IsForeign>false</a:IsForeign>
                        <a:Locality i:nil="true"/>
                        <a:PostOfficeBox i:nil="true"/>
                        <a:PostalCode>426000</a:PostalCode>
                        <a:RegionCode>18</a:RegionCode>
                        <a:StateRegistryCode i:nil="true"/>
                        <a:Street>пр. Мира</a:Street>
                        <a:AddressType>Legal</a:AddressType>
                     </a:OrganizationAddress>
                     <a:OrganizationAddress>
                        <a:AddressId>9506</a:AddressId>
                        <a:AddressLocationType i:nil="true"/>
                        <a:Apartment>85</a:Apartment>
                        <a:Building>55</a:Building>
                        <a:City>Ижевск</a:City>
                        <a:CountryCode>643</a:CountryCode>
                        <a:District i:nil="true"/>
                        <a:ForeignStreetAddress i:nil="true"/>
                        <a:House i:nil="true"/>
                        <a:IsForeign>false</a:IsForeign>
                        <a:Locality i:nil="true"/>
                        <a:PostOfficeBox i:nil="true"/>
                        <a:PostalCode>426000</a:PostalCode>
                        <a:RegionCode>18</a:RegionCode>
                        <a:StateRegistryCode i:nil="true"/>
                        <a:Street>пр. Мира</a:Street>
                        <a:AddressType>Mailing</a:AddressType>
                     </a:OrganizationAddress>
                  </a:Addresses>
                  <a:Bank i:nil="true"/>
                  <a:Bik i:nil="true"/>
                  <a:BoxAddress>638868f165994c6486b4994b7cd8f4f0@synerdocs.ru</a:BoxAddress>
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
                  <a:FirstName i:nil="true"/>
                  <a:Ifns>8888</a:Ifns>
                  <a:Inn>9217553504</a:Inn>
                  <a:InvoiceReglamentAccepted>true</a:InvoiceReglamentAccepted>
                  <a:IsForeignCompany>false</a:IsForeignCompany>
                  <a:IsJuridical>true</a:IsJuridical>
                  <a:Kpp>757644194</a:Kpp>
                  <a:LastName i:nil="true"/>
                  <a:LegalAddress>
                    <a:AddressId>9505</a:AddressId>
                     <a:AddressLocationType i:nil="true"/>
                     <a:Apartment>85</a:Apartment>
                     <a:Building>55</a:Building>
                     <a:City>Ижевск</a:City>
                     <a:CountryCode>643</a:CountryCode>
                     <a:District i:nil="true"/>
                     <a:ForeignStreetAddress i:nil="true"/>
                     <a:House i:nil="true"/>
                     <a:IsForeign>false</a:IsForeign>
                     <a:Locality i:nil="true"/>
                     <a:PostOfficeBox i:nil="true"/>
                     <a:PostalCode>426000</a:PostalCode>
                     <a:RegionCode>18</a:RegionCode>
                     <a:StateRegistryCode i:nil="true"/>
                     <a:Street>пр. Мира</a:Street>
                  </a:LegalAddress>
                  <a:LegalForm>ООО</a:LegalForm>
                  <a:LegalName>Общество с ограниченной ответственностью "Первая организация"</a:LegalName>
                  <a:MailingAddress>
                     <a:AddressId>9506</a:AddressId>
                     <a:AddressLocationType i:nil="true"/>
                     <a:Apartment>85</a:Apartment>
                     <a:Building>55</a:Building>
                     <a:City>Ижевск</a:City>
                     <a:CountryCode>643</a:CountryCode>
                     <a:District i:nil="true"/>
                     <a:ForeignStreetAddress i:nil="true"/>
                     <a:House i:nil="true"/>
                     <a:IsForeign>false</a:IsForeign>
                     <a:Locality i:nil="true"/>
                     <a:PostOfficeBox i:nil="true"/>
                     <a:PostalCode>426000</a:PostalCode>
                     <a:RegionCode>18</a:RegionCode>
                     <a:StateRegistryCode i:nil="true"/>
                     <a:Street>пр. Мира</a:Street>
                  </a:MailingAddress>
                  <a:MiddleName i:nil="true"/>
                  <a:Name>ООО "Первая организация"</a:Name>
                  <a:Ogrn>1065793377165</a:Ogrn>
                  <a:OperatorCode>2TS</a:OperatorCode>
                  <a:OperatorServiceName i:nil="true"/>
                  <a:OrganizationId>6348</a:OrganizationId>
                  <a:OrganizationStatus>Active</a:OrganizationStatus>
                  <a:OrganizationType>LegalEntity</a:OrganizationType>
                  <a:RoamingPackageRecipientId i:nil="true"/>
                  <a:ServiceCode>638868f1-6599-4c64-86b4-994b7cd8f4f0</a:ServiceCode>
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