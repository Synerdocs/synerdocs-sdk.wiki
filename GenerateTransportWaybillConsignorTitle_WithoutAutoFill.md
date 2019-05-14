Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:arr="http://schemas.microsoft.com/2003/10/Serialization/Arrays" xmlns:mid1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel.Common" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
	<soapenv:Header/>
	<soapenv:Body>
		<syn:GenerateTransportWaybillConsignorTitle>
			<syn:credentials>
				<mid:AuthToken>c64a2983-209c-4705-8ff7-172773dddb65</mid:AuthToken>
				<mid:BoxAddress>d35e15cafdaf4b60aa71d3ce6d7234c8@synerdocs.ru</mid:BoxAddress>
			</syn:credentials>
			<syn:request>
				<mid:Model>
					<mid:AdditionalInfo>
						<mid:InfoText>
							<mid:NameCodeObject>
								<mid:Code>SOLD_TO</mid:Code>
								<mid:Name>0001458642</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>TABNAM</mid:Code>
								<mid:Name>EDI_DC40</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>MANDT</mid:Code>
								<mid:Name>102</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>DOCNUM</mid:Code>
								<mid:Name>0000000201808284</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>DOCREL</mid:Code>
								<mid:Name>740</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>STATUS</mid:Code>
								<mid:Name>30</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>DIRECT</mid:Code>
								<mid:Name>1</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>OUTMOD</mid:Code>
								<mid:Name>2</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>DOCTYP</mid:Code>
								<mid:Name>/GLB/1GT_TM_FO_DESP_INFO</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>MESTYP</mid:Code>
								<mid:Name>/GLB/1GT_TM_FO_DESP_INFO</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>MESFCT</mid:Code>
								<mid:Name>FS</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>SNDPOR</mid:Code>
								<mid:Name>SAPCBV</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>SNDPRT</mid:Code>
								<mid:Name>LS</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>SNDPRN</mid:Code>
								<mid:Name>CBVPRST102</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>RCVPOR</mid:Code>
								<mid:Name>PI_AAE_EBS</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>RCVPRT</mid:Code>
								<mid:Name>LS</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>RCVPRN</mid:Code>
								<mid:Name>RUETSS0001</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>LC_STATUS</mid:Code>
								<mid:Name>02</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>EXECUTION_STATUS</mid:Code>
								<mid:Name>6</mid:Name>
							</mid:NameCodeObject>
							<mid:NameCodeObject>
								<mid:Code>INVOICING_STATUS</mid:Code>
								<mid:Name>04</mid:Name>
							</mid:NameCodeObject>
						</mid:InfoText>
					</mid:AdditionalInfo>
					<mid:FormatVersion>
						<mid:Code>1</mid:Code>
					</mid:FormatVersion>
					<mid:CargoDelivery>
						<mid:AdditionalInfo>
							<mid:InfoText>
								<mid:NameCodeObject>
									<mid:Code>DEST_LOC</mid:Code>
									<mid:Name>RU1C3668</mid:Name>
								</mid:NameCodeObject>
								<mid:NameCodeObject>
									<mid:Code>DEST_LOC_NAME</mid:Code>
									<mid:Name>Nestle Rossiya LLC</mid:Name>
								</mid:NameCodeObject>
							</mid:InfoText>
						</mid:AdditionalInfo>
						<mid:Address>
							<mid:AddressLocationType>
								<mid:Code>0</mid:Code>
							</mid:AddressLocationType>
							<mid:City>Vorsino Selo</mid:City>
							<mid:IsForeign>false</mid:IsForeign>
							<mid:PostalCode>249020</mid:PostalCode>
							<mid:RegionCode>40</mid:RegionCode>
							<mid:Street>Lyskina Ul</mid:Street>
						</mid:Address>
						<mid:Duration xmlns:d7p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel.Common">
							<d7p1:From>2017-06-16T00:00:00</d7p1:From>
						</mid:Duration>
						<mid:HandledAt>2017-06-16T00:00:00</mid:HandledAt>
					</mid:CargoDelivery>
					<mid:CargoDescription>
						<mid:Cargo>
							<mid:Name>Поставка</mid:Name>
						</mid:Cargo>
						<mid:HazardousSubstances xmlns:d7p1="http://schemas.microsoft.com/2003/10/Serialization/Arrays" i:nil="true"/>
					</mid:CargoDescription>
					<mid:CargoReception>
						<mid:AdditionalInfo>
							<mid:FileId i:nil="true"/>
							<mid:InfoText>
								<mid:NameCodeObject>
									<mid:Code>SOURCE_LOC</mid:Code>
									<mid:Name>RU1SRUTH</mid:Name>
								</mid:NameCodeObject>
								<mid:NameCodeObject>
									<mid:Code>SOURCE_LOC_NAME</mid:Code>
									<mid:Name>RU19 Kuban to DC NR</mid:Name>
								</mid:NameCodeObject>
								<mid:NameCodeObject>
									<mid:Code>SOURCE_LOC</mid:Code>
									<mid:Name>RU1SRUT4</mid:Name>
								</mid:NameCodeObject>
								<mid:NameCodeObject>
									<mid:Code>R3_DELIVERYTYPE</mid:Code>
									<mid:Name>NLCC</mid:Name>
								</mid:NameCodeObject>
							</mid:InfoText>
						</mid:AdditionalInfo>
						<mid:Address>
							<mid:AddressLocationType>
								<mid:Code>0</mid:Code>
							</mid:AddressLocationType>
							<mid:Apartment>2a</mid:Apartment>
							<mid:City>Timashevsk, Krasnodar region</mid:City>
							<mid:IsForeign>false</mid:IsForeign>
							<mid:PostalCode>352700</mid:PostalCode>
							<mid:RegionCode>23</mid:RegionCode>
							<mid:Street>Gibridnaya str.</mid:Street>
						</mid:Address>
						<mid:AuthorizedSignatureBy i:nil="true"/>
						<mid:Duration xmlns:d7p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel.Common">
							<d7p1:To>2017-06-26T23:59:59</d7p1:To>
						</mid:Duration>
						<mid:HandledAt>2017-06-21T03:52:00</mid:HandledAt>
					</mid:CargoReception>
					<mid:Carrier>
						<mid:Drivers>
							<mid:CarrierDriver>
								<mid:Requisites i:type="mid:IndividualCounterparty">
									<mid:FullName>
										<mid:FirstName>ГАРИН</mid:FirstName>
										<mid:LastName>СЕРГЕЙ</mid:LastName>
										<mid:MiddleName>АЛЕКСАНДРОВИЧ</mid:MiddleName>
									</mid:FullName>
								</mid:Requisites>
							</mid:CarrierDriver>
						</mid:Drivers>
						<mid:Requisites i:type="mid:LegalEntityCounterparty">
							<mid:Inn>7734397465</mid:Inn>
							<mid:Kpp>771401001</mid:Kpp>
							<mid:OrganizationName>Gardarika-Tsentr OOO / RUS-196158 Sankt-Peterburg</mid:OrganizationName>
						</mid:Requisites>
					</mid:Carrier>
					<mid:Consignee i:type="mid:LegalEntityCounterparty">
						<mid:AdditionalInfoForParticipants>0001458642</mid:AdditionalInfoForParticipants>
						<mid:Inn>7036293064</mid:Inn>
						<mid:OrganizationName>ООО Магазин</mid:OrganizationName>
					</mid:Consignee>
					<mid:Consignor i:type="mid:LegalEntityCounterparty">
						<mid:Inn>7705739450</mid:Inn>
						<mid:OrganizationName>ООО Нестле Россия</mid:OrganizationName>
					</mid:Consignor>
					<mid:VehiclesDescription>
						<mid:Quantity>1</mid:Quantity>
						<mid:Vehicles>
							<mid:Vehicle>
								<mid:AdditionalInfo>
									<mid:InfoText>
										<mid:NameCodeObject>
											<mid:Code>VEHICLE_ID</mid:Code>
											<mid:Name>RU1_VT3320_CAR_TENT</mid:Name>
										</mid:NameCodeObject>
										<mid:NameCodeObject>
											<mid:Code>MTR_NAME</mid:Code>
											<mid:Name>RU Car (tent) 33fp 20tn 82c.m.</mid:Name>
										</mid:NameCodeObject>
										<mid:NameCodeObject>
											<mid:Code>MTR_ID</mid:Code>
											<mid:Name>RU1_VT3320</mid:Name>
										</mid:NameCodeObject>
										<mid:NameCodeObject>
											<mid:Code>MOT</mid:Code>
											<mid:Name>01</mid:Name>
										</mid:NameCodeObject>
									</mid:InfoText>
								</mid:AdditionalInfo>
								<mid:Brand>RU Автомобиль (тент) 33п 20т 82к.м.</mid:Brand>
								<mid:RegistrationNumber>В909ХМ70</mid:RegistrationNumber>
							</mid:Vehicle>
						</mid:Vehicles>
					</mid:VehiclesDescription>
					<mid:WaybillNumberDate>
						<mid:Date>2017-06-28T07:12:45</mid:Date>
						<mid:Number>R100378312</mid:Number>
					</mid:WaybillNumberDate>
				</mid:Model>
			</syn:request>
		</syn:GenerateTransportWaybillConsignorTitle>
	</soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
	<s:Body>
		<GenerateTransportWaybillConsignorTitleResponse xmlns="http://synerdocs.ru">
			<GenerateTransportWaybillConsignorTitleResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
				<a:Status>
					<a:Code>0</a:Code>
					<a:Description>Операция выполнена успешно</a:Description>
					<a:Name>Success</a:Name>
				</a:Status>
				<a:ValidationResult i:nil="true"/>
				<a:GeneratedContent>
					<a:NamedContent>
						<a:Content>PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0id2luZG93cy0xMjUxIj8+DQo80ujy8+vD8PPn7u7y7/DSzSDN7uzl8NLNPSJSMTAwMzc4MzEyIiDE4PLg0s09IjI4LjA2LjIwMTciIMjk1ODp6z0iVE5fR1JVWk9UUFJfMjAxODA4MzBfOTE2MmZiYjMtM2JhMC00MGUzLTg4NGItZjU5YmM4N2Q0N2MxIiDC5fDx6P/U7vDs4PLgPSIxLjAwIiB4bWxucz0iaHR0cDovL3N5bmVyZG9jcy5ydS9jYXJkc2NoZW1hcy90cmFuc3BvcnRfd2F5YmlsbF92MSI+DQogIDzR4tP3xO7qzuHu8D4NCiAgICA80eLO3cTO8u/wIM3g6OzO8OM9InN5bmVyZG9jcyIgyM3N3ss9Ijc3MjgwNzU5MjgiIMjk3cTOPSIyVFMiIC8+DQogIDwv0eLT98Tu6s7h7vA+DQogIDzD8PPn7u7y7/Dg4ujy5ev8Pg0KICAgIDzI5NHiPg0KICAgICAgPNHi3svT9yDN4OjszvDjPSLOzs4gzeXx8uvlINDu8fHo/yIgyM3N3ss9Ijc3MDU3Mzk0NTAiIC8+DQogICAgPC/I5NHiPg0KICA8L8Pw8+fu7vLv8ODi6PLl6/w+DQogIDzD8PPn7u/u6/P34PLl6/wgyO30xOv/0/fg8fI9IjAwMDE0NTg2NDIiPg0KICAgIDzI5NHiPg0KICAgICAgPNHi3svT9yDN4OjszvDjPSLOzs4gzODj4Ofo7SIgyM3N3ss9IjcwMzYyOTMwNjQiIC8+DQogICAgPC/I5NHiPg0KICA8L8Pw8+fu7+7r8/fg8uXr/D4NCiAgPM3g6Ozl7e7i4O3o5cPw8+fgPg0KICAgIDzD8PPnPg0KICAgICAgPM3g6Ozl7e7i4O3o5T7P7vHy4OLq4DwvzeDo7OXt7uLg7ejlPg0KICAgIDwvw/Dz5z4NCiAgPC/N4Ojs5e3u4uDt6OXD8PPn4D4NCiAgPM/w6OXsw/Dz5+A+DQogICAgPMDk8OXxzOXx8uA+DQogICAgICA8wOTw0NQgyO3k5erxPSIzNTI3MDAiIMru5NDl4+ju7T0iMjMiIMPu8O7kPSJUaW1hc2hldnNrLCBLcmFzbm9kYXIgcmVnaW9uIiDT6+j24D0iR2licmlkbmF5YSBzdHIuIiDK4uDw8j0iMmEiIC8+DQogICAgPC/A5PDl8czl8fLgPg0KICAgIDzE4PLgwvDl7P/P7uTg9+jS0SDE4PLgz+7k4Pfo0tE9IjIxLjA2LjIwMTciIMLw5ez/z+7k4Pfo0tE9IjAzOjUyOjAwIiAvPg0KICAgIDzU4Ory6Pfl8eru5cTg8uDC8OXs/9Ph+/Lo/yDE4PLgz+7k4Pfo0tE9IjI2LjA2LjIwMTciIMLw5ez/z+7k4Pfo0tE9IjIzOjU5OjU5IiAvPg0KICAgIDzI7fvl0eLl5OXt6P8+DQogICAgICA80uXq8fLI7fQgyOTl7fLo9D0iU09VUkNFX0xPQyIgx+3g9+XtPSJSVTFTUlVUSCIgLz4NCiAgICAgIDzS5erx8sjt9CDI5OXt8uj0PSJTT1VSQ0VfTE9DX05BTUUiIMft4Pfl7T0iUlUxOSBLdWJhbiB0byBEQyBOUiIgLz4NCiAgICAgIDzS5erx8sjt9CDI5OXt8uj0PSJTT1VSQ0VfTE9DIiDH7eD35e09IlJVMVNSVVQ0IiAvPg0KICAgICAgPNLl6vHyyO30IMjk5e3y6PQ9IlIzX0RFTElWRVJZVFlQRSIgx+3g9+XtPSJOTENDIiAvPg0KICAgIDwvyO375dHi5eTl7ej/Pg0KICA8L8/w6OXsw/Dz5+A+DQogIDzR5OD34MPw8+fgPg0KICAgIDzA5PDl8czl8fLgPg0KICAgICAgPMDk8NDUIMjt5OXq8T0iMjQ5MDIwIiDK7uTQ5ePo7u09IjQwIiDD7vDu5D0iVm9yc2lubyBTZWxvIiDT6+j24D0iTHlza2luYSBVbCIgLz4NCiAgICA8L8Dk8OXxzOXx8uA+DQogICAgPMTg8uDC8OXs/8/u5OD36NLRIMTg8uDP7uTg9+jS0T0iMTYuMDYuMjAxNyIgwvDl7P/P7uTg9+jS0T0iMDA6MDA6MDAiIC8+DQogICAgPNTg6vLo9+Xx6u7lxODy4MLw5ez/z/Do4fvy6P8gxODy4M/u5OD36NLRPSIxNi4wNi4yMDE3IiDC8OXs/8/u5OD36NLRPSIwMDowMDowMCIgLz4NCiAgICA8yO375dHi5eTl7ej/Pg0KICAgICAgPNLl6vHyyO30IMjk5e3y6PQ9IkRFU1RfTE9DIiDH7eD35e09IlJVMUMzNjY4IiAvPg0KICAgICAgPNLl6vHyyO30IMjk5e3y6PQ9IkRFU1RfTE9DX05BTUUiIMft4Pfl7T0iTmVzdGxlIFJvc3NpeWEgTExDIiAvPg0KICAgIDwvyO375dHi5eTl7ej/Pg0KICA8L9Hk4Pfgw/Dz5+A+DQogIDzP5fDl4u7n9+jqPg0KICAgIDzI7fTOz+Xw5eLu5/fo6uU+DQogICAgICA8yOTR4j4NCiAgICAgICAgPNHi3svT9yDN4OjszvDjPSJHYXJkYXJpa2EtVHNlbnRyIE9PTyAvIFJVUy0xOTYxNTggU2Fua3QtUGV0ZXJidXJnIiDIzc3eyz0iNzczNDM5NzQ2NSIgys/PPSI3NzE0MDEwMDEiIC8+DQogICAgICA8L8jk0eI+DQogICAgPC/I7fTOz+Xw5eLu5/fo6uU+DQogICAgPMLu5Ojy5ev8Pg0KICAgICAgPNDl6uLo5+jy+z4NCiAgICAgICAgPMjk0eI+DQogICAgICAgICAgPNHi1Ms+DQogICAgICAgICAgICA81MjOINTg7Ojr6P89ItHF0MPFySIgyOz/PSLDwNDIzSIgzvL35fHy4u49IsDLxcrRwM3E0M7CyNciIC8+DQogICAgICAgICAgPC/R4tTLPg0KICAgICAgICA8L8jk0eI+DQogICAgICA8L9Dl6uLo5+jy+z4NCiAgICA8L8Lu5Ojy5ev8Pg0KICA8L8/l8OXi7uf36Oo+DQogIDzS8ODt8e/u8PLt7uXR8OXk8fLi7iDK7uvo9+Xx8uLuPSIxIj4NCiAgICA8zu/o8eDt6OXS8ODt8e/u8PLt7uPu0fDl5PHy4uA+DQogICAgICA80OXj6PHy8OD26O7t7fvpze7s5fA+wjkwOdXMNzA8L9Dl4+jx8vDg9uju7e376c3u7OXwPg0KICAgICAgPMzg8OrgPlJVIMDi8u7s7uHo6/wgKPLl7fIpIDMz7yAyMPIgODLqLuwuPC/M4PDq4D4NCiAgICAgIDzI7fvl0eLl5OXt6P8+DQogICAgICAgIDzS5erx8sjt9CDI5OXt8uj0PSJWRUhJQ0xFX0lEIiDH7eD35e09IlJVMV9WVDMzMjBfQ0FSX1RFTlQiIC8+DQogICAgICAgIDzS5erx8sjt9CDI5OXt8uj0PSJNVFJfTkFNRSIgx+3g9+XtPSJSVSBDYXIgKHRlbnQpIDMzZnAgMjB0biA4MmMubS4iIC8+DQogICAgICAgIDzS5erx8sjt9CDI5OXt8uj0PSJNVFJfSUQiIMft4Pfl7T0iUlUxX1ZUMzMyMCIgLz4NCiAgICAgICAgPNLl6vHyyO30IMjk5e3y6PQ9Ik1PVCIgx+3g9+XtPSIwMSIgLz4NCiAgICAgIDwvyO375dHi5eTl7ej/Pg0KICAgIDwvzu/o8eDt6OXS8ODt8e/u8PLt7uPu0fDl5PHy4uA+DQogIDwv0vDg7fHv7vDy7e7l0fDl5PHy4u4+DQogIDzI7fvl0eLl5OXt6P8+DQogICAgPNLl6vHyyO30IMjk5e3y6PQ9IlNPTERfVE8iIMft4Pfl7T0iMDAwMTQ1ODY0MiIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iVEFCTkFNIiDH7eD35e09IkVESV9EQzQwIiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJNQU5EVCIgx+3g9+XtPSIxMDIiIC8+DQogICAgPNLl6vHyyO30IMjk5e3y6PQ9IkRPQ05VTSIgx+3g9+XtPSIwMDAwMDAwMjAxODA4Mjg0IiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJET0NSRUwiIMft4Pfl7T0iNzQwIiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJTVEFUVVMiIMft4Pfl7T0iMzAiIC8+DQogICAgPNLl6vHyyO30IMjk5e3y6PQ9IkRJUkVDVCIgx+3g9+XtPSIxIiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJPVVRNT0QiIMft4Pfl7T0iMiIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iRE9DVFlQIiDH7eD35e09Ii9HTEIvMUdUX1RNX0ZPX0RFU1BfSU5GTyIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iTUVTVFlQIiDH7eD35e09Ii9HTEIvMUdUX1RNX0ZPX0RFU1BfSU5GTyIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iTUVTRkNUIiDH7eD35e09IkZTIiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJTTkRQT1IiIMft4Pfl7T0iU0FQQ0JWIiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJTTkRQUlQiIMft4Pfl7T0iTFMiIC8+DQogICAgPNLl6vHyyO30IMjk5e3y6PQ9IlNORFBSTiIgx+3g9+XtPSJDQlZQUlNUMTAyIiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJSQ1ZQT1IiIMft4Pfl7T0iUElfQUFFX0VCUyIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iUkNWUFJUIiDH7eD35e09IkxTIiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJSQ1ZQUk4iIMft4Pfl7T0iUlVFVFNTMDAwMSIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iTENfU1RBVFVTIiDH7eD35e09IjAyIiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJFWEVDVVRJT05fU1RBVFVTIiDH7eD35e09IjYiIC8+DQogICAgPNLl6vHyyO30IMjk5e3y6PQ9IklOVk9JQ0lOR19TVEFUVVMiIMft4Pfl7T0iMDQiIC8+DQogIDwvyO375dHi5eTl7ej/Pg0KPC/S6PLz68Pw8+fu7vLv8NLNPg==</a:Content>
						<a:Name>TN_GRUZOTPR_20180830_9162fbb3-3ba0-40e3-884b-f59bc87d47c1</a:Name>
					</a:NamedContent>
					<a:ValidationResult i:nil="true"/>
				</a:GeneratedContent>
			</GenerateTransportWaybillConsignorTitleResult>
		</GenerateTransportWaybillConsignorTitleResponse>
	</s:Body>
</s:Envelope>
```