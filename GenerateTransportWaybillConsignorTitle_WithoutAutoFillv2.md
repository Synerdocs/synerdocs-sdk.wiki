Запрос:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
	<s:Body>
		<GenerateTransportWaybillConsignorTitle xmlns="http://synerdocs.ru">
			<credentials xmlns:d4p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
				<d4p1:AuthToken>d6f491bd-3b1d-454a-8d4a-576bd78175d7</d4p1:AuthToken>
			</credentials>
			<request xmlns:d4p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
				<d4p1:Model>
					<!--Версия формата документа-->
					<d4p1:FormatVersion>
						<d4p1:Code>1</d4p1:Code>
					</d4p1:FormatVersion>
					<!--Описание сведений о сдаче груза (7 раздел ТрН)-->
					<d4p1:CargoDelivery>
						<d4p1:AdditionalInfo>
							<d4p1:InfoText>
								<d4p1:NameCodeObject>
									<d4p1:Code>Организация</d4p1:Code>
									<d4p1:Name>ООО "ПИТ-ПРОДУКТ"</d4p1:Name>
								</d4p1:NameCodeObject>
							</d4p1:InfoText>
						</d4p1:AdditionalInfo>
						<!--Адрес места сдачи груза-->
						<d4p1:Address>
							<d4p1:City>Елино д</d4p1:City>
							<d4p1:District>Солнечногорский р-н</d4p1:District>
							<d4p1:House>дом № 1</d4p1:House>
							<d4p1:PostalCode>141421</d4p1:PostalCode>
							<d4p1:RegionCode>50</d4p1:RegionCode>
							<d4p1:Street>Зеленоградская ул</d4p1:Street>
						</d4p1:Address>
					</d4p1:CargoDelivery>
					<!--Описание груза (3 раздел ТрН)-->
					<d4p1:CargoDescription>						
						<d4p1:Cargo>
							<!--Наименование груза-->
							<d4p1:Name>Колбасные изделия</d4p1:Name>
						</d4p1:Cargo>
						<d4p1:CargoArea>
							<!--Общий объем груза-->
							<d4p1:Total>
								<!--Масса брутто всего груза-->
								<d4p1:GrossWeight>
									<d4p1:Number>5764.375</d4p1:Number>
									<d4p1:UnitOfMeasure>
										<d4p1:Code>166</d4p1:Code>
										<d4p1:Name>кг</d4p1:Name>
									</d4p1:UnitOfMeasure>
								</d4p1:GrossWeight>
								<!--Количество мест всего-->
								<d4p1:NumberOfAreas>
									<d4p1:Number>41</d4p1:Number>
									<d4p1:UnitOfMeasure>
										<d4p1:Code>0000</d4p1:Code>
										<d4p1:Name>поддон</d4p1:Name>
									</d4p1:UnitOfMeasure>
								</d4p1:NumberOfAreas>
							</d4p1:Total>
							<!--Описание позиций груза-->
							<d4p1:Units>
								<d4p1:CargoAreaUnit>
									<!--Описание упаковки груза, заполняется, как код-значение-->
									<d4p1:ContainerType>
										<d4p1:Code>Упаковка</d4p1:Code>
										<d4p1:Name>Коробка на поддонах в стрейч пленке</d4p1:Name>
									</d4p1:ContainerType>
									<!--Количество мест-->
									<d4p1:NumberOfAreas>
										<d4p1:Number>3832</d4p1:Number>
									</d4p1:NumberOfAreas>
								</d4p1:CargoAreaUnit>
							</d4p1:Units>
						</d4p1:CargoArea>
					</d4p1:CargoDescription>
					<!--Данные о приеме груза (6 раздел ТрН)-->
					<d4p1:CargoReception>
						<d4p1:AdditionalInfo>
							<d4p1:InfoText>
								<d4p1:NameCodeObject>
									<d4p1:Code>Телефон</d4p1:Code>
									<d4p1:Name>(813-62)64-154</d4p1:Name>
								</d4p1:NameCodeObject>
								<d4p1:NameCodeObject>
									<d4p1:Code>Организация</d4p1:Code>
									<d4p1:Name>ООО "ПИТ-ПРОДУКТ", ИНН 4703058668</d4p1:Name>
								</d4p1:NameCodeObject>
							</d4p1:InfoText>
						</d4p1:AdditionalInfo>
						<!--Адрес места погрузки-->
						<d4p1:Address>
							<d4p1:City>Территория Южная часть промзоны Горелово</d4p1:City>
							<d4p1:District>Ломоносовский р-н</d4p1:District>
							<d4p1:House>дом № 3</d4p1:House>
							<d4p1:IsForeign>false</d4p1:IsForeign>
							<d4p1:PostalCode>188508</d4p1:PostalCode>
							<d4p1:RegionCode>47</d4p1:RegionCode>
							<d4p1:Street>Понссее ул.</d4p1:Street>
						</d4p1:Address>
						<!--Состояние груза при погрузке-->
						<d4p1:CargoState>
							<d4p1:Cargo>
								<!--Номер пломбы-->
								<d4p1:Seal>00376669</d4p1:Seal>
							</d4p1:Cargo>
							<!--Описание грузовых мест при погрузке-->
							<d4p1:CargoArea>
								<!--Всего по грузовым местам-->
								<d4p1:Total>
									<!--Масса брутто грузовых мест-->
									<d4p1:GrossWeight>
										<d4p1:Number>5763.375</d4p1:Number>
										<d4p1:UnitOfMeasure>
											<d4p1:Code>166</d4p1:Code>
											<d4p1:Name>кг</d4p1:Name>
										</d4p1:UnitOfMeasure>
									</d4p1:GrossWeight>
									<!--Количество мест-->
									<d4p1:NumberOfAreas>
										<d4p1:Number>3832</d4p1:Number>
									</d4p1:NumberOfAreas>
								</d4p1:Total>
								<d4p1:Units/>
							</d4p1:CargoArea>
						</d4p1:CargoState>
					</d4p1:CargoReception>
					<!--Данные о перевозчике и водителе (10 раздел ТрН)-->
					<d4p1:Carrier>
						<!--Информация о водителях-->
						<d4p1:Drivers>
							<d4p1:CarrierDriver>
								<!--Реквизиты водителя, в данном влучае ФЛ-->
								<d4p1:Requisites i:type="d4p1:IndividualCounterparty">									
									<!--ФИО водителя-->
									<d4p1:FullName>
										<d4p1:FirstName>Анатолий</d4p1:FirstName>
										<d4p1:LastName>Пухов</d4p1:LastName>
										<d4p1:MiddleName>Сергеевич</d4p1:MiddleName>
									</d4p1:FullName>
								</d4p1:Requisites>
								<d4p1:RouteSheets/>
							</d4p1:CarrierDriver>
						</d4p1:Drivers>
						<!--Данные о перевозчике (ТЛК)-->
						<d4p1:Requisites i:type="d4p1:LegalEntityCounterparty">
							<d4p1:Inn>5045054929</d4p1:Inn>
							<d4p1:OrganizationName>ООО ЛТЛ Компани</d4p1:OrganizationName>
						</d4p1:Requisites>
					</d4p1:Carrier>
					<!--Данные о грузополучателе (2 раздел ТрН), в данном случае ЮЛ-->
					<d4p1:Consignee i:type="d4p1:LegalEntityCounterparty">
						<!--Адрес грузополучателя-->
						<d4p1:Address>
							<d4p1:City>Елино д</d4p1:City>
							<d4p1:District>Солнечногорский р-н</d4p1:District>
							<d4p1:House>дом № 1</d4p1:House>
							<d4p1:PostalCode>141421</d4p1:PostalCode>
							<d4p1:RegionCode>50</d4p1:RegionCode>
							<d4p1:Street>Зеленоградская ул</d4p1:Street>
						</d4p1:Address>
						<d4p1:Inn>4703058668</d4p1:Inn>
						<d4p1:OrganizationName>ООО "ПИТ-ПРОДУКТ"</d4p1:OrganizationName>
					</d4p1:Consignee>
					<!--Данные о грузоотправителе (1 раздел ТрН), в данном случае ЮЛ-->
					<d4p1:Consignor i:type="d4p1:LegalEntityCounterparty">
						<!--Адрес грузоотправителя-->
						<d4p1:Address>
							<d4p1:City>Территория Южная часть промзоны Горелово</d4p1:City>
							<d4p1:District>Ломоносовский р-н</d4p1:District>
							<d4p1:House>дом № 3</d4p1:House>
							<d4p1:PostalCode>188508</d4p1:PostalCode>
							<d4p1:RegionCode>47</d4p1:RegionCode>
							<d4p1:Street>Понссе ул.</d4p1:Street>
						</d4p1:Address>
						<d4p1:Contact>
							<d4p1:Phone>(813-62)64-154</d4p1:Phone>
						</d4p1:Contact>
						<d4p1:Inn>4703058668</d4p1:Inn>
						<d4p1:OrganizationName>ООО "ПИТ-ПРОДУКТ"</d4p1:OrganizationName>
					</d4p1:Consignor>
					<!--Указания грузоотправителя(5 раздел ТрН)-->
					<d4p1:ConsignorInstructions>
						<d4p1:CarriageInstructions>
							<!--Тапературный режим-->
							<d4p1:TemperatureCondition>
								<d4p1:MaximumTemperature>6</d4p1:MaximumTemperature>
								<d4p1:MinimumTemperature>2</d4p1:MinimumTemperature>
							</d4p1:TemperatureCondition>
						</d4p1:CarriageInstructions>
						<!--Объявленная стоимость груза-->
						<d4p1:DeclaredAmount>
							<d4p1:Total>
								<d4p1:Text>Девятсот девяносто пять тысяч четыреста сорок пять реблей 27 копеек</d4p1:Text>
							</d4p1:Total>
						</d4p1:DeclaredAmount>
					</d4p1:ConsignorInstructions>
					<!--Сопроводительные документы (4 раздел ТрН)-->
					<d4p1:ShippingDocuments>
						<d4p1:ShippingDocument>
							<d4p1:Name>Сертификаты, накладные, свидетельства</d4p1:Name>
						</d4p1:ShippingDocument>
						<d4p1:ShippingDocument>
							<d4p1:Number>491721</d4p1:Number>
							<d4p1:Name>Накладная</d4p1:Name>
						</d4p1:ShippingDocument>
						<d4p1:ShippingDocument>
							<d4p1:Number>491812</d4p1:Number>
							<d4p1:Name>Накладная</d4p1:Name>
						</d4p1:ShippingDocument>
						<d4p1:ShippingDocument>
							<d4p1:Number>491815</d4p1:Number>
							<d4p1:Name>Накладная</d4p1:Name>
						</d4p1:ShippingDocument>
						<d4p1:ShippingDocument>
							<d4p1:Number>491819</d4p1:Number>
							<d4p1:Name>Накладная</d4p1:Name>
						</d4p1:ShippingDocument>
					</d4p1:ShippingDocuments>
					<!--Данные о транспортных средствах-->
					<d4p1:VehiclesDescription>
						<d4p1:Vehicles>
							<!--Данные о тягаче-->
							<d4p1:Vehicle>
								<d4p1:Brand>Вольво</d4p1:Brand>
								<d4p1:RegistrationNumber>Р 162 ХТ 199</d4p1:RegistrationNumber>
							</d4p1:Vehicle>
							<!--Данные о прицепе-->
							<d4p1:Vehicle>
								<d4p1:RegistrationNumber>ВУ 7649 77</d4p1:RegistrationNumber>
							</d4p1:Vehicle>
						</d4p1:Vehicles>
					</d4p1:VehiclesDescription>
					<!--Номер и дата ТрН-->
					<d4p1:WaybillNumberDate>
						<d4p1:Date>2019-12-14T00:00:00</d4p1:Date>
						<d4p1:Number>586</d4p1:Number>
					</d4p1:WaybillNumberDate>
				</d4p1:Model>
				<!--Дполнительные опции при генерации-->
				<d4p1:Options>
					<!--Признак необходмиости проверки корректности генерируемого контента (соответствия xml-схеме)-->
					<d4p1:ValidateContent>true</d4p1:ValidateContent>
				</d4p1:Options>
			</request>
		</GenerateTransportWaybillConsignorTitle>
	</s:Body>
</s:Envelope>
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
                  <!--Контент титула ГО ТрН-->
                  <a:Content>PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0id2luZG93cy0xMjUxIj8+DQo80ujy8+vD8PPn7u7y7/DSzSDN7uzl8NLNPSI1ODYiIMTg8uDSzT0iMTQuMTIuMjAxOSIgyOTU4OnrPSJUTl9HUlVaT1RQUl8yMDIwMDExNF9kMjAxNGMzNy01MjZiLTQ3MTMtODNlYi1jNTI3NWUwYzdiZGEiIMLl8PHo/9Tu8Ozg8uA9IjEuMDAiIHhtbG5zPSJodHRwOi8vc3luZXJkb2NzLnJ1L2NhcmRzY2hlbWFzL3RyYW5zcG9ydF93YXliaWxsX3YxIj4NCiAgPNHi0/fE7urO4e7wPg0KICAgIDzR4s7dxM7y7/AgzeDo7M7w4z0ic3luZXJkb2NzIiDIzc3eyz0iNzcyODA3NTkyOCIgyOTdxM49IjJUUyIgLz4NCiAgPC/R4tP3xO7qzuHu8D4NCiAgPMPw8+fu7vLv8ODi6PLl6/w+DQogICAgPMjk0eI+DQogICAgICA80eLey9P3IM3g6OzO8OM9Is7OziAmcXVvdDvPyNItz9DOxNPK0iZxdW90OyIgyM3N3ss9IjQ3MDMwNTg2NjgiIC8+DQogICAgPC/I5NHiPg0KICAgIDzA5PDl8T4NCiAgICAgIDzA5PDQ1CDI7eTl6vE9IjE4ODUwOCIgyu7k0OXj6O7tPSI0NyIg0ODp7u09Isvu7O7t7vHu4vHq6Okg8C3tIiDD7vDu5D0i0uXw8Ojy7vDo/yDe5u3g/yD34PHy/CDv8O7s5+7t+yDD7vDl6+7i7iIg0+vo9uA9Is/u7fHx5SDz6y4iIMTu7D0i5O7sILkgMyIgLz4NCiAgICA8L8Dk8OXxPg0KICAgIDzK7u3y4OryINLr9D0iKDgxMy02Mik2NC0xNTQiIC8+DQogIDwvw/Dz5+7u8u/w4OLo8uXr/D4NCiAgPMPw8+fu7+7r8/fg8uXr/D4NCiAgICA8yOTR4j4NCiAgICAgIDzR4t7L0/cgzeDo7M7w4z0izs7OICZxdW90O8/I0i3P0M7E08rSJnF1b3Q7IiDIzc3eyz0iNDcwMzA1ODY2OCIgLz4NCiAgICA8L8jk0eI+DQogICAgPMDk8OXxPg0KICAgICAgPMDk8NDUIMjt5OXq8T0iMTQxNDIxIiDK7uTQ5ePo7u09IjUwIiDQ4Onu7T0i0e7r7eX37e7j7vDx6ujpIPAt7SIgw+7w7uQ9IsXr6O3uIOQiINPr6PbgPSLH5evl7e7j8ODk8erg/yDz6yIgxO7sPSLk7uwguSAxIiAvPg0KICAgIDwvwOTw5fE+DQogIDwvw/Dz5+7v7uvz9+Dy5ev8Pg0KICA8zeDo7OXt7uLg7ejlw/Dz5+A+DQogICAgPMPw8+c+DQogICAgICA8zeDo7OXt7uLg7ejlPsru6+Hg8e375SDo5+Tl6+j/PC/N4Ojs5e3u4uDt6OU+DQogICAgPC/D8PPnPg0KICAgIDzD8PPn7uL75czl8fLgPg0KICAgICAgPMPw8+fu4u7lzOXx8u4+DQogICAgICAgIDzC6OTS4PD7IMjk5e3y6PQ9ItPv4Oru4urgIiDH7eD35e09Isru8O7h6uAg7eAg7+7k5O7t4PUg4iDx8vDl6fcg7+vl7erlIiAvPg0KICAgICAgICA8yu7r6Pfl8fLi7szl8fI+DQogICAgICAgICAgPNfo8evuPjM4MzI8L9fo8evuPg0KICAgICAgICA8L8ru6+j35fHy4u7M5fHyPg0KICAgICAgPC/D8PPn7uLu5czl8fLuPg0KICAgICAgPMLx5ePuPg0KICAgICAgICA8yu7r6Pfl8fLi7szl8fIgxeTo7ej24Mjn7OXw5e3o/z0iMDAwMCIgzeDo7MXkyOfsPSLv7uTk7u0iPg0KICAgICAgICAgIDzX6PHr7j40MTwv1+jx6+4+DQogICAgICAgIDwvyu7r6Pfl8fLi7szl8fI+DQogICAgICAgIDzM4PHx4MHw8/Ly7iDF5Ojt6PbgyOfs5fDl7ej/PSIxNjYiIM3g6OzF5Mjn7D0i6uMiPg0KICAgICAgICAgIDzX6PHr7j41NzY0LjM3NTwv1+jx6+4+DQogICAgICAgIDwvzODx8eDB8PPy8u4+DQogICAgICA8L8Lx5ePuPg0KICAgIDwvw/Dz5+7i++XM5fHy4D4NCiAgPC/N4Ojs5e3u4uDt6OXD8PPn4D4NCiAgPNHu7/Du4u7k6PLl6/zt++XE7urz7OXt8vvN4MPw8+cgzeDo7OXt7uLg7ejlPSLR5fDy6PTo6uDy+ywg7eDq6+Dk7fvlLCDx4ujk5fLl6/zx8uLgIiAvPg0KICA80e7v8O7i7uTo8uXr/O375cTu6vPs5e3y+83gw/Dz5yDN4Ojs5e3u4uDt6OU9Is3g6uvg5O3g/yIgze7s5fA9IjQ5MTcyMSIgLz4NCiAgPNHu7/Du4u7k6PLl6/zt++XE7urz7OXt8vvN4MPw8+cgzeDo7OXt7uLg7ejlPSLN4Orr4OTt4P8iIM3u7OXwPSI0OTE4MTIiIC8+DQogIDzR7u/w7uLu5Ojy5ev87fvlxO7q8+zl7fL7zeDD8PPnIM3g6Ozl7e7i4O3o5T0izeDq6+Dk7eD/IiDN7uzl8D0iNDkxODE1IiAvPg0KICA80e7v8O7i7uTo8uXr/O375cTu6vPs5e3y+83gw/Dz5yDN4Ojs5e3u4uDt6OU9Is3g6uvg5O3g/yIgze7s5fA9IjQ5MTgxOSIgLz4NCiAgPNPq4Ofg7ej/w/Dz5+7u8u/w4OLo8uXr/z4NCiAgICA80OXq7uzl7eTg9ujozs/l8OXi7ufq5T4NCiAgICAgIDzS5ezv5fDg8vPw7fvp0OXm6Owg0uXs7+Xw4PLz8ODN5c3o5uU9IjIiINLl7O/l8ODy8/DgzeXC+/jlPSI2IiAvPg0KICAgIDwv0OXq7uzl7eTg9ujozs/l8OXi7ufq5T4NCiAgICA8zuH6/+Lr5e3t4P/R8u7o7O7x8vw+DQogICAgICA80fLu6Ozu8fL8Pg0KICAgICAgICA8z/Du7+jx/P4+xOXi//Lx7vIg5OXi/+3u8fLuIO//8vwg8vvx//cg9+Xy+/Dl8fLgIPHu8O7qIO//8vwg8OXh6+XpIDI3IOru7+Xl6jwvz/Du7+jx/P4+DQogICAgICA8L9Hy7ujs7vHy/D4NCiAgICA8L87h+v/i6+Xt7eD/0fLu6Ozu8fL8Pg0KICA8L9Pq4Ofg7ej/w/Dz5+7u8u/w4OLo8uXr/z4NCiAgPM/w6OXsw/Dz5+A+DQogICAgPMDk8OXxzOXx8uA+DQogICAgICA8wOTw0NQgyO3k5erxPSIxODg1MDgiIMru5NDl4+ju7T0iNDciINDg6e7tPSLL7uzu7e7x7uLx6ujpIPAt7SIgw+7w7uQ9ItLl8PDo8u7w6P8g3ubt4P8g9+Dx8vwg7/Du7Ofu7fsgw+7w5evu4u4iINPr6PbgPSLP7u3x8eXlIPPrLiIgxO7sPSLk7uwguSAzIiAvPg0KICAgIDwvwOTw5fHM5fHy4D4NCiAgICA81ODq8uj35fHq7uXR7vHy7v/t6OU+DQogICAgICA8w/Dz5z4NCiAgICAgICAgPM7v6+7s4ejw7uLg7ejlPjAwMzc2NjY5PC/O7+vu7OHo8O7i4O3o5T4NCiAgICAgIDwvw/Dz5z4NCiAgICAgIDzD8PPn7uL75czl8fLgPg0KICAgICAgICA8wvHl4+4+DQogICAgICAgICAgPMru6+j35fHy4u7M5fHyPg0KICAgICAgICAgICAgPNfo8evuPjM4MzI8L9fo8evuPg0KICAgICAgICAgIDwvyu7r6Pfl8fLi7szl8fI+DQogICAgICAgICAgPMzg8fHgwfDz8vLuIMXk6O3o9uDI5+zl8OXt6P89IjE2NiIgzeDo7MXkyOfsPSLq4yI+DQogICAgICAgICAgICA81+jx6+4+NTc2My4zNzU8L9fo8evuPg0KICAgICAgICAgIDwvzODx8eDB8PPy8u4+DQogICAgICAgIDwvwvHl4+4+DQogICAgICA8L8Pw8+fu4vvlzOXx8uA+DQogICAgPC/U4Ory6Pfl8eru5dHu8fLu/+3o5T4NCiAgICA8yO375dHi5eTl7ej/Pg0KICAgICAgPNLl6vHyyO30IMjk5e3y6PQ9ItLl6+X07u0iIMft4Pfl7T0iKDgxMy02Mik2NC0xNTQiIC8+DQogICAgICA80uXq8fLI7fQgyOTl7fLo9D0izvDj4O3o5+D26P8iIMft4Pfl7T0izs7OICZxdW90O8/I0i3P0M7E08rSJnF1b3Q7LCDIzc0gNDcwMzA1ODY2OCIgLz4NCiAgICA8L8jt++XR4uXk5e3o/z4NCiAgPC/P8Ojl7MPw8+fgPg0KICA80eTg9+DD8PPn4D4NCiAgICA8wOTw5fHM5fHy4D4NCiAgICAgIDzA5PDQ1CDI7eTl6vE9IjE0MTQyMSIgyu7k0OXj6O7tPSI1MCIg0ODp7u09ItHu6+3l9+3u4+7w8ero6SDwLe0iIMPu8O7kPSLF6+jt7iDkIiDT6+j24D0ix+Xr5e3u4/Dg5PHq4P8g8+siIMTu7D0i5O7sILkgMSIgLz4NCiAgICA8L8Dk8OXxzOXx8uA+DQogICAgPMjt++XR4uXk5e3o/z4NCiAgICAgIDzS5erx8sjt9CDI5OXt8uj0PSLO8OPg7ejn4Pbo/yIgx+3g9+XtPSLOzs4gJnF1b3Q7z8jSLc/QzsTTytImcXVvdDsiIC8+DQogICAgPC/I7fvl0eLl5OXt6P8+DQogIDwv0eTg9+DD8PPn4D4NCiAgPM/l8OXi7uf36Oo+DQogICAgPMjt9M7P5fDl4u7n9+jq5T4NCiAgICAgIDzI5NHiPg0KICAgICAgICA80eLey9P3IM3g6OzO8OM9Is7OziDL0ssgyu7s7+Dt6CIgyM3N3ss9IjUwNDUwNTQ5MjkiIC8+DQogICAgICA8L8jk0eI+DQogICAgPC/I7fTOz+Xw5eLu5/fo6uU+DQogICAgPMLu5Ojy5ev8Pg0KICAgICAgPNDl6uLo5+jy+z4NCiAgICAgICAgPMjk0eI+DQogICAgICAgICAgPNHi1Ms+DQogICAgICAgICAgICA81MjOINTg7Ojr6P89Is/z9e7iIiDI7P89IsDt4PLu6+jpIiDO8vfl8fLi7j0i0eXw4+Xl4uj3IiAvPg0KICAgICAgICAgIDwv0eLUyz4NCiAgICAgICAgPC/I5NHiPg0KICAgICAgPC/Q5eri6Ofo8vs+DQogICAgPC/C7uTo8uXr/D4NCiAgPC/P5fDl4u7n9+jqPg0KICA80vDg7fHv7vDy7e7l0fDl5PHy4u4+DQogICAgPM7v6PHg7ejl0vDg7fHv7vDy7e7j7tHw5eTx8uLgPg0KICAgICAgPNDl4+jx8vDg9uju7e376c3u7OXwPtAgMTYyINXSIDE5OTwv0OXj6PHy8OD26O7t7fvpze7s5fA+DQogICAgICA8zODw6uA+wu7r/OLuPC/M4PDq4D4NCiAgICA8L87v6PHg7ejl0vDg7fHv7vDy7e7j7tHw5eTx8uLgPg0KICAgIDzO7+jx4O3o5dLw4O3x7+7w8u3u4+7R8OXk8fLi4D4NCiAgICAgIDzQ5ePo8fLw4Pbo7u3t++nN7uzl8D7C0yA3NjQ5IDc3PC/Q5ePo8fLw4Pbo7u3t++nN7uzl8D4NCiAgICA8L87v6PHg7ejl0vDg7fHv7vDy7e7j7tHw5eTx8uLgPg0KICA8L9Lw4O3x7+7w8u3u5dHw5eTx8uLuPg0KPC/S6PLz68Pw8+fu7vLv8NLNPg==</a:Content>
                  <!--Наименование файла титула Го ТрН-->
                  <a:Name>TN_GRUZOTPR_20200114_d2014c37-526b-4713-83eb-c5275e0c7bda.xml</a:Name>
               </a:NamedContent>
               <a:ValidationResult>
                  <a:FormatControlErrors/>
                  <a:GeneralStatus>
                     <a:Code>1</a:Code>
                     <a:Description>Успешно</a:Description>
                     <a:Name>Success</a:Name>
                  </a:GeneralStatus>
                  <a:XsdErrors i:nil="true"/>
               </a:ValidationResult>
            </a:GeneratedContent>
         </GenerateTransportWaybillConsignorTitleResult>
      </GenerateTransportWaybillConsignorTitleResponse>
   </s:Body>
</s:Envelope>
```