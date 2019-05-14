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
					<!--Дополнительная информация по документу-->
					<!--Заполняется в формате Код - Значение-->
					<!--Может быть указано не более 20 экземпляров значений-->					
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
					<!--Версия формата титула Грузоотправителя транспортной накладной-->
					<!--Обязательный параметр-->
					<mid:FormatVersion>
						<!--Действующая вресия титула Грузоотправителя-->
						<mid:Code>1</mid:Code>
					</mid:FormatVersion>
					<!--Раздел "7. Сдача груза" Трансопртной накладной-->
					<mid:CargoDelivery>
						<!--Дополнительная информация по сдаче груза-->
						<!--Заполняется в формате Код - Значение-->
						<!--Может быть указано не более 20 экземпляров значений-->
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
						<!--Адрес доставки-->
						<mid:Address>
							<!--Тип адреса-->
							<mid:AddressLocationType>
								<!--Заполняется из перечисления AddressLocationType-->
								<!--0 - Адрес в РФ-->
								<mid:Code>0</mid:Code>
							</mid:AddressLocationType>
							<mid:City>Vorsino Selo</mid:City>
							<mid:PostalCode>249020</mid:PostalCode>
							<mid:RegionCode>40</mid:RegionCode>
							<mid:Street>Lyskina Ul</mid:Street>
						</mid:Address>
						<!--Фактическая дата и время прибытия и убытия для сдачи груза-->
						<mid:Duration xmlns:d7p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel.Common">
							<!--Фактическая дата прибытия для сдачи груза-->
							<d7p1:From>2017-06-16T00:00:00</d7p1:From>
						</mid:Duration>
						<!--Дата и время подачи транспортного средства для сдачи груза (плановая)-->
						<mid:HandledAt>2017-06-16T00:00:00</mid:HandledAt>
					</mid:CargoDelivery>
					<!--Раздел "3. Наименование груза" Транспортной накладной-->
					<mid:CargoDescription>
						<!--Описание груза-->
						<mid:Cargo>
							<!--Наименование груза-->
							<!--Обязательно поле-->
							<mid:Name>Поставка</mid:Name>
						</mid:Cargo>
					</mid:CargoDescription>
					<!--Раздел "6.  Прием груза" Транспортной накладной-->
					<mid:CargoReception>
						<!--Дополнительная информация по приему груза-->
						<!--Заполняется в формате Код - Значение-->
						<!--Может быть указано не более 20 экземпляров значений-->
						<mid:AdditionalInfo>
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
						<!--Адрес приема груза для дсотавки-->
						<mid:Address>
							<!--Тип адреса-->
							<mid:AddressLocationType>
								<!--Заполняется из перечисления AddressLocationType-->
								<!--0 - Адрес в РФ-->
								<mid:Code>0</mid:Code>
							</mid:AddressLocationType>
							<mid:Apartment>2a</mid:Apartment>
							<mid:City>Timashevsk, Krasnodar region</mid:City>
							<mid:IsForeign>false</mid:IsForeign>
							<mid:PostalCode>352700</mid:PostalCode>
							<mid:RegionCode>23</mid:RegionCode>
							<mid:Street>Gibridnaya str.</mid:Street>
						</mid:Address>
						<!--Фактическая дата и время прибытия и убытия для примема груза-->
						<mid:Duration xmlns:d7p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel.Common">
							<!--Фактическая дата убытия для приема груза-->
							<d7p1:To>2017-06-26T23:59:59</d7p1:To>
						</mid:Duration>
						<!--Дата и время подачи транспортного средства под погрузку (плановая)-->
						<mid:HandledAt>2017-06-21T03:52:00</mid:HandledAt>
					</mid:CargoReception>
					<!--Раздел "11. Транспортное средство" Трансопртной накладной-->
					<mid:VehiclesDescription>
						<!--Количество транcпортных средств-->
						<mid:Quantity>1</mid:Quantity>
						<!--Описание транспортных средств (массив записей)-->
						<mid:Vehicles>
							<!--Описание траснпортного средства (экземпляр)-->
							<mid:Vehicle>
								<!--Дополнительная информация по транспортного средства-->
								<!--Заполняется в формате Код - Значение-->
								<!--Может быть указано не более 20 экземпляров значений-->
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
								<!--Марка трансопртного средства-->
								<mid:Brand>RU Автомобиль (тент) 33п 20т 82к.м.</mid:Brand>
								<!--Регситрационный номер ТС-->
								<mid:RegistrationNumber>В909ХМ70</mid:RegistrationNumber>
							</mid:Vehicle>
						</mid:Vehicles>
					</mid:VehiclesDescription>
					<!--Дата и номер трансопртной накладной-->
					<mid:WaybillNumberDate>
						<mid:Date>2017-06-28T07:12:45</mid:Date>
						<mid:Number>R100378312</mid:Number>
					</mid:WaybillNumberDate>
				</mid:Model>
				<!--Дополнительные параметр генерации траснпортной накладной-->
				<!--Позволяют автоматически заполнить роли участников обмена (служебная информация) и сведения разделов:
					"1.Грузоотправитель"
					"2. Грузополучатель"
					"10. Перевозчик в части Перевозчика (ТЛК) и Водителя, если он является сотрудником сторонней по отношению к Перевозчику организации"-->
				<!--Опциональный раздел, может быть заполнено одно или несоклько полей-->
				<mid:Options>
					<!--Данные о BoxId участником могут быть получены с помощью методов поиска оргнизаций в сервисе-->					
					<!--Перевозчик(ТЛК)-->
					<mid:CarrierBoxId>ad5db881e1fa4781b9465079fda11c10@synerdocs.ru</mid:CarrierBoxId>
					<!--Грузополучатель-->
					<mid:ConsigeeBoxId>2166039e05c34398bdc210d8da39b579@synerdocs.ru</mid:ConsigeeBoxId>
					<!--Грузоотправитель-->
					<mid:ConsignorBoxId>d35e15cafdaf4b60aa71d3ce6d7234c8@synerdocs.ru</mid:ConsignorBoxId>
					<!--Водитель-->
					<mid:DriverBoxId>09ce161dfe6344858ec79418b7a90624@synerdocs.ru</mid:DriverBoxId>
					<mid:ValidateContent>false</mid:ValidateContent>
				</mid:Options>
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
				<!--Результат выплнения операции-->
				<a:Status>
					<a:Code>0</a:Code>
					<a:Description>Операция выполнена успешно</a:Description>
					<a:Name>Success</a:Name>
				</a:Status>
				<a:ValidationResult i:nil="true"/>
				<a:GeneratedContent>
					<a:NamedContent>
						<!--Контент титула Грузоотправителя в Base64-->
						<a:Content>PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0id2luZG93cy0xMjUxIj8+DQo80ujy8+vD8PPn7u7y7/DSzSDN7uzl8NLNPSJSMTAwMzc4MzEyIiDE4PLg0s09IjI4LjA2LjIwMTciIMjk1ODp6z0iVE5fR1JVWk9UUFJfMjAxODA4MzBfZTc1NDZlYjgtNzA3Ny00MDA1LWJiMzUtNmRhMjJiNWU0NWZlIiDC5fDx6P/U7vDs4PLgPSIxLjAwIiB4bWxucz0iaHR0cDovL3N5bmVyZG9jcy5ydS9jYXJkc2NoZW1hcy90cmFuc3BvcnRfd2F5YmlsbF92MSI+DQogIDzR4tP3xO7qzuHu8D4NCiAgICA80/fg8fLt6OrdxM4g0ujv0/fg8fLt6Org3cTOPSLD8PPn7u7y7/Dg4ujy5ev8IiDO8u/w4OLo8uXr/NLo8vPr4D0idHJ1ZSI+MlRTZDM1ZTE1Y2EtZmRhZi00YjYwLWFhNzEtZDNjZTZkNzIzNGM4PC/T9+Dx8u3o6t3Ezj4NCiAgICA80/fg8fLt6OrdxM4g0ujv0/fg8fLt6Org3cTOPSLP5fDl4u7n9+jqIiDO8u/w4OLo8uXr/NLo8vPr4D0iZmFsc2UiPjJUU2FkNWRiODgxLWUxZmEtNDc4MS1iOTQ2LTUwNzlmZGExMWMxMDwv0/fg8fLt6OrdxM4+DQogICAgPNP34PHy7ejq3cTOINLo79P34PHy7ejq4N3Ezj0iwu7k6PLl6/wiIM7y7/Dg4ujy5ev80ujy8+vgPSJmYWxzZSI+MlRTMDljZTE2MWQtZmU2My00NDg1LThlYzctOTQxOGI3YTkwNjI0PC/T9+Dx8u3o6t3Ezj4NCiAgICA80/fg8fLt6OrdxM4g0ujv0/fg8fLt6Org3cTOPSLD8PPn7u/u6/P34PLl6/wiIM7y7/Dg4ujy5ev80ujy8+vgPSJmYWxzZSI+MlRTMjE2NjAzOWUtMDVjMy00Mzk4LWJkYzItMTBkOGRhMzliNTc5PC/T9+Dx8u3o6t3Ezj4NCiAgICA80eLO3cTO8u/wIM3g6OzO8OM9InN5bmVyZG9jcyIgyM3N3ss9Ijc3MjgwNzU5MjgiIMjk3cTOPSIyVFMiIC8+DQogIDwv0eLT98Tu6s7h7vA+DQogIDzD8PPn7u7y7/Dg4ujy5ev8Pg0KICAgIDzI5NHiPg0KICAgICAgPNHi3svT9yDN4OjszvDjPSLOzs4gzeXx8uvlINDu8fHo/yIgyM3N3ss9Ijc3MDU3Mzk0NTAiIMrPzz0iNzcwNTAxMDAxIiAvPg0KICAgIDwvyOTR4j4NCiAgICA8wOTw5fE+DQogICAgICA8wOTw0NQgyO3k5erxPSIxMTUwNTQiIMru5NDl4+ju7T0iNzciIMPu8O7kPSLjLiDM7vHq4uAiINPr6PbgPSLv6y4gz+Di5evl9urg/yIgxO7sPSLkLiAyIiDK7vDv8/E9IvHy8C4gMSIgLz4NCiAgICA8L8Dk8OXxPg0KICA8L8Pw8+fu7vLv8ODi6PLl6/w+DQogIDzD8PPn7u/u6/P34PLl6/w+DQogICAgPMjk0eI+DQogICAgICA80eLey9P3IM3g6OzO8OM9Is7OziDM4OPg5+jtIiDIzc3eyz0iNzAzNjI5MzA2NCIgys/PPSIyMzg2NDQxODkiIC8+DQogICAgPC/I5NHiPg0KICAgIDzA5PDl8T4NCiAgICAgIDzA5PDQ1CDI7eTl6vE9IjM5NDAwOCIgyu7k0OXj6O7tPSIzNiIgw+7w7uQ9IuMuIMLu8O7t5eYiINPr6PbgPSLz6y4gwOLo4Oru7fHy8PPq8u7w4CDR8/Xu4+4iIMTu7D0i5C4gODYiIMri4PDyPSLq4i4gMjE5IiAvPg0KICAgIDwvwOTw5fE+DQogIDwvw/Dz5+7v7uvz9+Dy5ev8Pg0KICA8zeDo7OXt7uLg7ejlw/Dz5+A+DQogICAgPMPw8+c+DQogICAgICA8zeDo7OXt7uLg7ejlPs/u8fLg4urgPC/N4Ojs5e3u4uDt6OU+DQogICAgPC/D8PPnPg0KICA8L83g6Ozl7e7i4O3o5cPw8+fgPg0KICA8z/Do5ezD8PPn4D4NCiAgICA8wOTw5fHM5fHy4D4NCiAgICAgIDzA5PDQ1CDI7eTl6vE9IjM1MjcwMCIgyu7k0OXj6O7tPSIyMyIgw+7w7uQ9IlRpbWFzaGV2c2ssIEtyYXNub2RhciByZWdpb24iINPr6PbgPSJHaWJyaWRuYXlhIHN0ci4iIMri4PDyPSIyYSIgLz4NCiAgICA8L8Dk8OXxzOXx8uA+DQogICAgPMTg8uDC8OXs/8/u5OD36NLRIMTg8uDP7uTg9+jS0T0iMjEuMDYuMjAxNyIgwvDl7P/P7uTg9+jS0T0iMDM6NTI6MDAiIC8+DQogICAgPNTg6vLo9+Xx6u7lxODy4MLw5ez/0+H78uj/IMTg8uDP7uTg9+jS0T0iMjYuMDYuMjAxNyIgwvDl7P/P7uTg9+jS0T0iMjM6NTk6NTkiIC8+DQogICAgPMjt++XR4uXk5e3o/z4NCiAgICAgIDzS5erx8sjt9CDI5OXt8uj0PSJTT1VSQ0VfTE9DIiDH7eD35e09IlJVMVNSVVRIIiAvPg0KICAgICAgPNLl6vHyyO30IMjk5e3y6PQ9IlNPVVJDRV9MT0NfTkFNRSIgx+3g9+XtPSJSVTE5IEt1YmFuIHRvIERDIE5SIiAvPg0KICAgICAgPNLl6vHyyO30IMjk5e3y6PQ9IlNPVVJDRV9MT0MiIMft4Pfl7T0iUlUxU1JVVDQiIC8+DQogICAgICA80uXq8fLI7fQgyOTl7fLo9D0iUjNfREVMSVZFUllUWVBFIiDH7eD35e09Ik5MQ0MiIC8+DQogICAgPC/I7fvl0eLl5OXt6P8+DQogIDwvz/Do5ezD8PPn4D4NCiAgPNHk4Pfgw/Dz5+A+DQogICAgPMDk8OXxzOXx8uA+DQogICAgICA8wOTw0NQgyO3k5erxPSIyNDkwMjAiIMru5NDl4+ju7T0iNDAiIMPu8O7kPSJWb3JzaW5vIFNlbG8iINPr6PbgPSJMeXNraW5hIFVsIiAvPg0KICAgIDwvwOTw5fHM5fHy4D4NCiAgICA8xODy4MLw5ez/z+7k4Pfo0tEgxODy4M/u5OD36NLRPSIxNi4wNi4yMDE3IiDC8OXs/8/u5OD36NLRPSIwMDowMDowMCIgLz4NCiAgICA81ODq8uj35fHq7uXE4PLgwvDl7P/P8Ojh+/Lo/yDE4PLgz+7k4Pfo0tE9IjE2LjA2LjIwMTciIMLw5ez/z+7k4Pfo0tE9IjAwOjAwOjAwIiAvPg0KICAgIDzI7fvl0eLl5OXt6P8+DQogICAgICA80uXq8fLI7fQgyOTl7fLo9D0iREVTVF9MT0MiIMft4Pfl7T0iUlUxQzM2NjgiIC8+DQogICAgICA80uXq8fLI7fQgyOTl7fLo9D0iREVTVF9MT0NfTkFNRSIgx+3g9+XtPSJOZXN0bGUgUm9zc2l5YSBMTEMiIC8+DQogICAgPC/I7fvl0eLl5OXt6P8+DQogIDwv0eTg9+DD8PPn4D4NCiAgPM/l8OXi7uf36Oo+DQogICAgPMjt9M7P5fDl4u7n9+jq5T4NCiAgICAgIDzI5NHiPg0KICAgICAgICA80eLey9P3IM3g6OzO8OM9Is7OziDO4e7nIiDIzc3eyz0iNzczNDM5NzQ2NSIgys/PPSI3NzE0MDEwMDEiIC8+DQogICAgICA8L8jk0eI+DQogICAgICA8wOTw5fE+DQogICAgICAgIDzA5PDQ1CDI7eTl6vE9IjEyNzAxNSIgyu7k0OXj6O7tPSI3NyIgw+7w7uQ9IuMuIMzu8eri4CIg0+vo9uA9IvPrLiDC//Lx6uD/IiDE7uw9IuQuIDI3IiDK7vDv8/E9IvHy8C4gMTMiIMri4PDyPSL98i/v7uwv6u7sIDMvVklJLzM0IiAvPg0KICAgICAgPC/A5PDl8T4NCiAgICA8L8jt9M7P5fDl4u7n9+jq5T4NCiAgPC/P5fDl4u7n9+jqPg0KICA80vDg7fHv7vDy7e7l0fDl5PHy4u4gyu7r6Pfl8fLi7j0iMSI+DQogICAgPM7v6PHg7ejl0vDg7fHv7vDy7e7j7tHw5eTx8uLgPg0KICAgICAgPNDl4+jx8vDg9uju7e376c3u7OXwPsI5MDnVzDcwPC/Q5ePo8fLw4Pbo7u3t++nN7uzl8D4NCiAgICAgIDzM4PDq4D5SVSDA4vLu7O7h6Ov8ICjy5e3yKSAzM+8gMjDyIDgy6i7sLjwvzODw6uA+DQogICAgICA8yO375dHi5eTl7ej/Pg0KICAgICAgICA80uXq8fLI7fQgyOTl7fLo9D0iVkVISUNMRV9JRCIgx+3g9+XtPSJSVTFfVlQzMzIwX0NBUl9URU5UIiAvPg0KICAgICAgICA80uXq8fLI7fQgyOTl7fLo9D0iTVRSX05BTUUiIMft4Pfl7T0iUlUgQ2FyICh0ZW50KSAzM2ZwIDIwdG4gODJjLm0uIiAvPg0KICAgICAgICA80uXq8fLI7fQgyOTl7fLo9D0iTVRSX0lEIiDH7eD35e09IlJVMV9WVDMzMjAiIC8+DQogICAgICAgIDzS5erx8sjt9CDI5OXt8uj0PSJNT1QiIMft4Pfl7T0iMDEiIC8+DQogICAgICA8L8jt++XR4uXk5e3o/z4NCiAgICA8L87v6PHg7ejl0vDg7fHv7vDy7e7j7tHw5eTx8uLgPg0KICA8L9Lw4O3x7+7w8u3u5dHw5eTx8uLuPg0KICA8yO375dHi5eTl7ej/Pg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJTT0xEX1RPIiDH7eD35e09IjAwMDE0NTg2NDIiIC8+DQogICAgPNLl6vHyyO30IMjk5e3y6PQ9IlRBQk5BTSIgx+3g9+XtPSJFRElfREM0MCIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iTUFORFQiIMft4Pfl7T0iMTAyIiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJET0NOVU0iIMft4Pfl7T0iMDAwMDAwMDIwMTgwODI4NCIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iRE9DUkVMIiDH7eD35e09Ijc0MCIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iU1RBVFVTIiDH7eD35e09IjMwIiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJESVJFQ1QiIMft4Pfl7T0iMSIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iT1VUTU9EIiDH7eD35e09IjIiIC8+DQogICAgPNLl6vHyyO30IMjk5e3y6PQ9IkRPQ1RZUCIgx+3g9+XtPSIvR0xCLzFHVF9UTV9GT19ERVNQX0lORk8iIC8+DQogICAgPNLl6vHyyO30IMjk5e3y6PQ9Ik1FU1RZUCIgx+3g9+XtPSIvR0xCLzFHVF9UTV9GT19ERVNQX0lORk8iIC8+DQogICAgPNLl6vHyyO30IMjk5e3y6PQ9Ik1FU0ZDVCIgx+3g9+XtPSJGUyIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iU05EUE9SIiDH7eD35e09IlNBUENCViIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iU05EUFJUIiDH7eD35e09IkxTIiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJTTkRQUk4iIMft4Pfl7T0iQ0JWUFJTVDEwMiIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iUkNWUE9SIiDH7eD35e09IlBJX0FBRV9FQlMiIC8+DQogICAgPNLl6vHyyO30IMjk5e3y6PQ9IlJDVlBSVCIgx+3g9+XtPSJMUyIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iUkNWUFJOIiDH7eD35e09IlJVRVRTUzAwMDEiIC8+DQogICAgPNLl6vHyyO30IMjk5e3y6PQ9IkxDX1NUQVRVUyIgx+3g9+XtPSIwMiIgLz4NCiAgICA80uXq8fLI7fQgyOTl7fLo9D0iRVhFQ1VUSU9OX1NUQVRVUyIgx+3g9+XtPSI2IiAvPg0KICAgIDzS5erx8sjt9CDI5OXt8uj0PSJJTlZPSUNJTkdfU1RBVFVTIiDH7eD35e09IjA0IiAvPg0KICA8L8jt++XR4uXk5e3o/z4NCjwv0ujy8+vD8PPn7u7y7/DSzT4=</a:Content>
						<!--Наименование сгенерированного документа по шаблону-->
						<a:Name>TN_GRUZOTPR_20180830_e7546eb8-7077-4005-bb35-6da22b5e45fe</a:Name>
					</a:NamedContent>
					<a:ValidationResult i:nil="true"/>
				</a:GeneratedContent>
			</GenerateTransportWaybillConsignorTitleResult>
		</GenerateTransportWaybillConsignorTitleResponse>
	</s:Body>
</s:Envelope>
```