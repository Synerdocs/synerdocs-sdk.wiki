Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:arr="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
	<soapenv:Header/>
	<soapenv:Body>
		<syn:SendMessage>
			<syn:authToken>5984d05a-baea-461f-bdb9-ea2059d29a8b</syn:authToken>
			<syn:message>
				<mid:Documents>
					<mid:Document>
						<!--Контент титула ГО в кодировке Base64-->
						<mid:Content>PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0id2luZG93cy0xMjUxIj8+DQo80ujy8+vD8PPn7u7y7/DSzSDN7uzl8NLNPSI1ODYiIMTg8uDSzT0iMTQuMTIuMjAxOSIgyOTU4OnrPSJUTl9HUlVaT1RQUl8yMDIwMDExM18zZDBmZDA0Ny00OGY4LTQ4N2EtYTU4Yy1hMDlmNjZkOGYyZjgiIMLl8PHo/9Tu8Ozg8uA9IjEuMDAiIHhtbG5zPSJodHRwOi8vc3luZXJkb2NzLnJ1L2NhcmRzY2hlbWFzL3RyYW5zcG9ydF93YXliaWxsX3YxIj4NCiAgPNHi0/fE7urO4e7wPg0KICAgIDzR4s7dxM7y7/AgzeDo7M7w4z0ic3luZXJkb2NzIiDIzc3eyz0iNzcyODA3NTkyOCIgyOTdxM49IjJUUyIgLz4NCiAgPC/R4tP3xO7qzuHu8D4NCiAgPMPw8+fu7vLv8ODi6PLl6/w+DQogICAgPMjk0eI+DQogICAgICA80eLey9P3IM3g6OzO8OM9Is7OziAmcXVvdDvPyNItz9DOxNPK0iZxdW90OyIgyM3N3ss9IjQ3MDMwNTg2NjgiIC8+DQogICAgPC/I5NHiPg0KICAgIDzA5PDl8T4NCiAgICAgIDzA5PDQ1CDI7eTl6vE9IjE4ODUwOCIgyu7k0OXj6O7tPSI0NyIg0ODp7u09Isvu7O7t7vHu4vHq6Okg8C3tIiDD7vDu5D0i0uXw8Ojy7vDo/yDe5u3g/yD34PHy/CDv8O7s5+7t+yDD7vDl6+7i7iIg0+vo9uA9Is/u7fHx5SDz6y4iIMTu7D0i5O7sILkgMyIgLz4NCiAgICA8L8Dk8OXxPg0KICAgIDzK7u3y4OryINLr9D0iKDgxMy02Mik2NC0xNTQiIC8+DQogIDwvw/Dz5+7u8u/w4OLo8uXr/D4NCiAgPMPw8+fu7+7r8/fg8uXr/D4NCiAgICA8yOTR4j4NCiAgICAgIDzR4t7L0/cgzeDo7M7w4z0izs7OICZxdW90O8/I0i3P0M7E08rSJnF1b3Q7IiDIzc3eyz0iNDcwMzA1ODY2OCIgLz4NCiAgICA8L8jk0eI+DQogICAgPMDk8OXxPg0KICAgICAgPMDk8NDUIMjt5OXq8T0iMTQxNDIxIiDK7uTQ5ePo7u09IjUwIiDQ4Onu7T0i0e7r7eX37e7j7vDx6ujpIPAt7SIgw+7w7uQ9IsXr6O3uIOQiINPr6PbgPSLH5evl7e7j8ODk8erg/yDz6yIgxO7sPSLk7uwguSAxIiAvPg0KICAgIDwvwOTw5fE+DQogIDwvw/Dz5+7v7uvz9+Dy5ev8Pg0KICA8zeDo7OXt7uLg7ejlw/Dz5+A+DQogICAgPMPw8+c+DQogICAgICA8zeDo7OXt7uLg7ejlPsru6+Hg8e375SDo5+Tl6+j/PC/N4Ojs5e3u4uDt6OU+DQogICAgPC/D8PPnPg0KICAgIDzD8PPn7uL75czl8fLgPg0KICAgICAgPMPw8+fu4u7lzOXx8u4+DQogICAgICAgIDzC6OTS4PD7IMjk5e3y6PQ9ItPv4Oru4urgIiDH7eD35e09Isru8O7h6uAg7eAg7+7k5O7t4PUg4iDx8vDl6fcg7+vl7erlIiAvPg0KICAgICAgICA8yu7r6Pfl8fLi7szl8fI+DQogICAgICAgICAgPNfo8evuPjM4MzI8L9fo8evuPg0KICAgICAgICA8L8ru6+j35fHy4u7M5fHyPg0KICAgICAgPC/D8PPn7uLu5czl8fLuPg0KICAgICAgPMLx5ePuPg0KICAgICAgICA8yu7r6Pfl8fLi7szl8fIgxeTo7ej24Mjn7OXw5e3o/z0iMDAwMCIgzeDo7MXkyOfsPSLv7uTk7u0iPg0KICAgICAgICAgIDzX6PHr7j40MTwv1+jx6+4+DQogICAgICAgIDwvyu7r6Pfl8fLi7szl8fI+DQogICAgICAgIDzM4PHx4MHw8/Ly7iDF5Ojt6PbgyOfs5fDl7ej/PSIxNjYiIM3g6OzF5Mjn7D0i6uMiPg0KICAgICAgICAgIDzX6PHr7j41NzY0LjM3NTwv1+jx6+4+DQogICAgICAgIDwvzODx8eDB8PPy8u4+DQogICAgICA8L8Lx5ePuPg0KICAgIDwvw/Dz5+7i++XM5fHy4D4NCiAgPC/N4Ojs5e3u4uDt6OXD8PPn4D4NCiAgPNHu7/Du4u7k6PLl6/zt++XE7urz7OXt8vvN4MPw8+cgzeDo7OXt7uLg7ejlPSLR5fDy6PTo6uDy+ywg7eDq6+Dk7fvlLCDx4ujk5fLl6/zx8uLgIiAvPg0KICA80e7v8O7i7uTo8uXr/O375cTu6vPs5e3y+83gw/Dz5yDN4Ojs5e3u4uDt6OU9Is3g6uvg5O3g/yIgze7s5fA9IjQ5MTcyMSIgLz4NCiAgPNHu7/Du4u7k6PLl6/zt++XE7urz7OXt8vvN4MPw8+cgzeDo7OXt7uLg7ejlPSLN4Orr4OTt4P8iIM3u7OXwPSI0OTE4MTIiIC8+DQogIDzR7u/w7uLu5Ojy5ev87fvlxO7q8+zl7fL7zeDD8PPnIM3g6Ozl7e7i4O3o5T0izeDq6+Dk7eD/IiDN7uzl8D0iNDkxODE1IiAvPg0KICA80e7v8O7i7uTo8uXr/O375cTu6vPs5e3y+83gw/Dz5yDN4Ojs5e3u4uDt6OU9Is3g6uvg5O3g/yIgze7s5fA9IjQ5MTgxOSIgLz4NCiAgPNPq4Ofg7ej/w/Dz5+7u8u/w4OLo8uXr/z4NCiAgICA80OXq7uzl7eTg9ujozs/l8OXi7ufq5T4NCiAgICAgIDzS5ezv5fDg8vPw7fvp0OXm6Owg0uXs7+Xw4PLz8ODN5c3o5uU9IjIiINLl7O/l8ODy8/DgzeXC+/jlPSI2IiAvPg0KICAgIDwv0OXq7uzl7eTg9ujozs/l8OXi7ufq5T4NCiAgICA8zuH6/+Lr5e3t4P/R8u7o7O7x8vw+DQogICAgICA80fLu6Ozu8fL8Pg0KICAgICAgICA8z/Du7+jx/P4+xOXi//Lx7vIg5OXi/+3u8fLuIO//8vwg8vvx//cg9+Xy+/Dl8fLgIPHu8O7qIO//8vwg8OXh6+XpIDI3IOru7+Xl6jwvz/Du7+jx/P4+DQogICAgICA8L9Hy7ujs7vHy/D4NCiAgICA8L87h+v/i6+Xt7eD/0fLu6Ozu8fL8Pg0KICA8L9Pq4Ofg7ej/w/Dz5+7u8u/w4OLo8uXr/z4NCiAgPM/w6OXsw/Dz5+A+DQogICAgPMDk8OXxzOXx8uA+DQogICAgICA8wOTw0NQgyO3k5erxPSIxODg1MDgiIMru5NDl4+ju7T0iNDciINDg6e7tPSLL7uzu7e7x7uLx6ujpIPAt7SIgw+7w7uQ9ItLl8PDo8u7w6P8g3ubt4P8g9+Dx8vwg7/Du7Ofu7fsgw+7w5evu4u4iINPr6PbgPSLP7u3x8eXlIPPrLiIgxO7sPSLk7uwguSAzIiAvPg0KICAgIDwvwOTw5fHM5fHy4D4NCiAgICA81ODq8uj35fHq7uXR7vHy7v/t6OU+DQogICAgICA8w/Dz5z4NCiAgICAgICAgPM7v6+7s4ejw7uLg7ejlPjAwMzc2NjY5PC/O7+vu7OHo8O7i4O3o5T4NCiAgICAgIDwvw/Dz5z4NCiAgICAgIDzD8PPn7uL75czl8fLgPg0KICAgICAgICA8wvHl4+4+DQogICAgICAgICAgPMru6+j35fHy4u7M5fHyPg0KICAgICAgICAgICAgPNfo8evuPjM4MzI8L9fo8evuPg0KICAgICAgICAgIDwvyu7r6Pfl8fLi7szl8fI+DQogICAgICAgICAgPMzg8fHgwfDz8vLuIMXk6O3o9uDI5+zl8OXt6P89IjE2NiIgzeDo7MXkyOfsPSLq4yI+DQogICAgICAgICAgICA81+jx6+4+NTc2My4zNzU8L9fo8evuPg0KICAgICAgICAgIDwvzODx8eDB8PPy8u4+DQogICAgICAgIDwvwvHl4+4+DQogICAgICA8L8Pw8+fu4vvlzOXx8uA+DQogICAgPC/U4Ory6Pfl8eru5dHu8fLu/+3o5T4NCiAgICA8yO375dHi5eTl7ej/Pg0KICAgICAgPNLl6vHyyO30IMjk5e3y6PQ9ItLl6+X07u0iIMft4Pfl7T0iKDgxMy02Mik2NC0xNTQiIC8+DQogICAgICA80uXq8fLI7fQgyOTl7fLo9D0izvDj4O3o5+D26P8iIMft4Pfl7T0izs7OICZxdW90O8/I0i3P0M7E08rSJnF1b3Q7LCDIzc0gNDcwMzA1ODY2OCIgLz4NCiAgICA8L8jt++XR4uXk5e3o/z4NCiAgPC/P8Ojl7MPw8+fgPg0KICA80eTg9+DD8PPn4D4NCiAgICA8wOTw5fHM5fHy4D4NCiAgICAgIDzA5PDQ1CDI7eTl6vE9IjE0MTQyMSIgyu7k0OXj6O7tPSI1MCIg0ODp7u09ItHu6+3l9+3u4+7w8ero6SDwLe0iIMPu8O7kPSLF6+jt7iDkIiDT6+j24D0ix+Xr5e3u4/Dg5PHq4P8g8+siIMTu7D0i5O7sILkgMSIgLz4NCiAgICA8L8Dk8OXxzOXx8uA+DQogICAgPMjt++XR4uXk5e3o/z4NCiAgICAgIDzS5erx8sjt9CDI5OXt8uj0PSLO8OPg7ejn4Pbo/yIgx+3g9+XtPSLOzs4gJnF1b3Q7z8jSLc/QzsTTytImcXVvdDsiIC8+DQogICAgPC/I7fvl0eLl5OXt6P8+DQogIDwv0eTg9+DD8PPn4D4NCiAgPM/l8OXi7uf36Oo+DQogICAgPMjt9M7P5fDl4u7n9+jq5T4NCiAgICAgIDzI5NHiPg0KICAgICAgICA80eLey9P3IM3g6OzO8OM9Is7OziDL0ssgyu7s7+Dt6CIgyM3N3ss9IjUwNDUwNTQ5MjkiIC8+DQogICAgICA8L8jk0eI+DQogICAgPC/I7fTOz+Xw5eLu5/fo6uU+DQogICAgPMLu5Ojy5ev8Pg0KICAgICAgPNDl6uLo5+jy+z4NCiAgICAgICAgPMjk0eI+DQogICAgICAgICAgPNHi1Ms+DQogICAgICAgICAgICA81MjOINTg7Ojr6P89Is/z9e7iIiDI7P89IsDt4PLu6+jpIiDO8vfl8fLi7j0i0eXw4+Xl4uj3IiAvPg0KICAgICAgICAgIDwv0eLUyz4NCiAgICAgICAgPC/I5NHiPg0KICAgICAgPC/Q5eri6Ofo8vs+DQogICAgPC/C7uTo8uXr/D4NCiAgPC/P5fDl4u7n9+jqPg0KICA80vDg7fHv7vDy7e7l0fDl5PHy4u4+DQogICAgPM7v6PHg7ejl0vDg7fHv7vDy7e7j7tHw5eTx8uLgPg0KICAgICAgPNDl4+jx8vDg9uju7e376c3u7OXwPtAgMTYyINXSIDE5OTwv0OXj6PHy8OD26O7t7fvpze7s5fA+DQogICAgICA8zODw6uA+wu7r/OLuPC/M4PDq4D4NCiAgICA8L87v6PHg7ejl0vDg7fHv7vDy7e7j7tHw5eTx8uLgPg0KICAgIDzO7+jx4O3o5dLw4O3x7+7w8u3u4+7R8OXk8fLi4D4NCiAgICAgIDzQ5ePo8fLw4Pbo7u3t++nN7uzl8D7C0yA3NjQ5IDc3PC/Q5ePo8fLw4Pbo7u3t++nN7uzl8D4NCiAgICA8L87v6PHg7ejl0vDg7fHv7vDy7e7j7tHw5eTx8uLgPg0KICA8L9Lw4O3x7+7w8u3u5dHw5eTx8uLuPg0KPC/S6PLz68Pw8+fu7vLv8NLNPg==</mid:Content>
						<!--Перечисление участников документооборота ТрН и их ролей-->
						<!--В перечень участников документооборота должны входить получатели документа (Recipients) и отправитель документа-->
						<mid:DocumentFlowParticipants>
							<!--Данные об абоненте - исполнителе роли-->
							<!--Обратите внимание, что указание ящика и подразделения - обязательно-->
							<mid:DocumentFlowParticipantShortInfo>
								<!--Ящик организации-->								
								<mid:BoxId>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</mid:BoxId>
								<!--Подразделение организации-->								
								<mid:DepartmentId>41BC4678-2B22-4C0C-BE74-4DB86BF6ECAA</mid:DepartmentId>
								<!--Данные о роли участника-->
								<mid:Roles>
									<mid:EnumValue>
										<!--Код роли - значение из перечисления DocumentFlowParticipantRole-->
										<!--1 - Грузоотправитель-->
										<!--Указание исполнителя роли Грузоотправителя опционально. Данная роль будет автоматически назначена отправителю документа-->
										<mid:Code>1</mid:Code>
									</mid:EnumValue>
								</mid:Roles>
							</mid:DocumentFlowParticipantShortInfo>
							<mid:DocumentFlowParticipantShortInfo>
								<!--Обратите внимание, что одна и та же организация может исполнять несколько ролей, см. исполнителя роли Грузоотправителя-->
								<mid:BoxId>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</mid:BoxId>
								<mid:DepartmentId>8DF54CEC-595F-46CE-BB83-1F873A7B960F</mid:DepartmentId>
								<mid:Roles>
									<mid:EnumValue>
										<!--2 - Грузополучатель-->
										<!--Указание исполнителя роли грузополучателя обязательно-->
										<mid:Code>2</mid:Code>
									</mid:EnumValue>
								</mid:Roles>
							</mid:DocumentFlowParticipantShortInfo>
							<mid:DocumentFlowParticipantShortInfo>
								<mid:BoxId>46b49fc62b224710a34845a8c1d3afcf@synerdocs.ru</mid:BoxId>
								<mid:DepartmentId>DB41CC67-6A4D-4FBD-84B0-D3285B3232D0</mid:DepartmentId>
								<mid:Roles>
									<mid:EnumValue>
									     <!--4 - Перевозчик (ТЛК)-->
										<!--Указание исполнителя роли перевозчика (ТЛК) опционально-->
										<mid:Code>4</mid:Code>
									</mid:EnumValue>
								</mid:Roles>
							</mid:DocumentFlowParticipantShortInfo>
							<mid:DocumentFlowParticipantShortInfo>
								<mid:BoxId>46b49fc62b224710a34845a8c1d3afcf@synerdocs.ru</mid:BoxId>
								<mid:DepartmentId>0247E372-8A78-4E76-9AA0-E7F38E4A5A0F</mid:DepartmentId>
								<mid:Roles>
									<mid:EnumValue>
										<!--3 - Водитель-->
										<!--Указание исполнителя роли водителя опционально-->
										<mid:Code>3</mid:Code>
									</mid:EnumValue>
								</mid:Roles>
							</mid:DocumentFlowParticipantShortInfo>
						</mid:DocumentFlowParticipants>
						<!--Тип документа-->
						<mid:DocumentTypeInfo>
							<mid:DocumentType>
								<!--Значение из перечисления DocumentType-->
								<!--30 - Транспортная накладная (титул грузоотправителя)-->
								<mid:Code>30</mid:Code>
							</mid:DocumentType>
						</mid:DocumentTypeInfo>
						<!--Наименование файла документа, может быть скопировано из метода генерации титула-->
						<mid:FileName>TN_GRUZOTPR_20200113_3d0fd047-48f8-487a-a58c-a09f66d8f2f8.xml</mid:FileName>
						<!--ИД документа. После успешной отправки документа ему будет присвоен идентификатор в сервсие, по которому будет осуществляться работа с документом-->
						<mid:Id>51f8-497a-158c-a09f66d8f2f1</mid:Id>
						<mid:Name>Транспортная накладная № 586 от 14.12.2019</mid:Name>
						<mid:NeedSign>true</mid:NeedSign>
					</mid:Document>
				</mid:Documents>
				<!--Реквизиты отправителя документа-->
				<!--Отправителю должна быть присвоена одна из ролей (DocumentFlowParticipants), при этом данные по ящику и подразделению должны совпадать-->
				<mid:From>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</mid:From>
				<mid:FromDepartment>41BC4678-2B22-4C0C-BE74-4DB86BF6ECAA</mid:FromDepartment>
				<mid:Id>6818-4561a-a58c-a09f66d8f2f8</mid:Id>
				<!--Данные о получателях документа-->
				<!--Каждому из получателей документа  должна быть присвоена одна из ролей (DocumentFlowParticipants), при этом данные по ящику и подразделению должны совпадать-->
				<mid:Recipients>
					<mid:MessageRecipient>
						<mid:DepartmentId>8DF54CEC-595F-46CE-BB83-1F873A7B960F</mid:DepartmentId>
						<mid:OrganizationBoxId>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</mid:OrganizationBoxId>
					</mid:MessageRecipient>
					<mid:MessageRecipient>
						<mid:DepartmentId>DB41CC67-6A4D-4FBD-84B0-D3285B3232D0</mid:DepartmentId>
						<mid:OrganizationBoxId>46b49fc62b224710a34845a8c1d3afcf@synerdocs.ru</mid:OrganizationBoxId>
					</mid:MessageRecipient>
					<mid:MessageRecipient>
						<mid:DepartmentId>0247E372-8A78-4E76-9AA0-E7F38E4A5A0F</mid:DepartmentId>
						<mid:OrganizationBoxId>46b49fc62b224710a34845a8c1d3afcf@synerdocs.ru</mid:OrganizationBoxId>
					</mid:MessageRecipient>
				</mid:Recipients>
				<mid:Signs>
					<!--Данные о подписи документа-->
					<mid:Sign>
						<!--ИД документа, к которому относится ЭП-->
						<mid:DocumentId>51f8-497a-158c-a09f66d8f2f1</mid:DocumentId>
						<!--ИД ЭП, после отправки ЭП будет присвоен ИД в сервисе-->
						<mid:Id>78f1-427a-158c-a09f66d8f5f8</mid:Id>
						<!--Контент ЭП-->
						<mid:Raw>MIAGCSqGSIb3DQEHAqCAMIACAQExDjAMBggqhQMHAQECAwUAMIAGCSqGSIb3DQEH
AQAAoIIMGTCCDBUwggt/oAMCAQICBwctMIkssa4wDAYIKoUDBwEBAwMFADCCAlkx
GDAWBgUqhQNkARINMTAzMTgwMTk2MjA5MjFZMFcGA1UECx5QBB4EQgQ0BDUEOwAg
BDwENQQ2BDoEPgRABD8EPgRABDAEQgQ4BDIEPQQ+BDMEPgAgBDQEPgQ6BEMEPAQ1
BD0EQgQ+BD4EMQQ+BEAEPgRCBDAxRzBFBgNVBAkePgQzAC4AIAQYBDYENQQyBEEE
OgAsACAEPwQ1BEAALgAgBCEENQQyBDUEQAQ9BEsEOQAsACAENAAuACAANgAxMRUw
EwYDVQQHHgwEGAQ2BDUEMgRBBDoxOTA3BgNVBAgeMAAxADgAIAQjBDQEPARDBEAE
QgRBBDoEMARPACAEQAQ1BEEEPwRDBDEEOwQ4BDoEMDELMAkGA1UEBhMCUlUxIzAh
BgkqhkiG9w0BCQEWFHN1cHBvcnRAc3luZXJkb2NzLnJ1MRkwFwYDVQQqHhAAMgAw
ADEAMgAtADUAMQAyMTUwMwYDVQQEHiwEIwQmACAAMgAgBBMEIwQmACAARABlAHYA
IABTAHkAbgBlAHIAZABvAGMAczE7MDkGCSqGSIb3DQEJAh4sADAAMAAxADgAMwA1
ADAANQA2ADgAMAA5AC8AMQA4ADMANQAwADUANgA4ADAxGjAYBggqhQMDgQMBARIM
MDAxODM1MDU2ODA5MSEwHwYDVQQKHhgEHgQeBB4AIAQUBBgEIAQVBBoEIgQjBBwx
RzBFBgNVBAMePgQjBCYAIAAyACAEEwQjBCYAIABEAGUAdgAgAFMAeQBuAGUAcgBk
AG8AYwBzACAAMgAwADEAMgAtADUAMQAyMB4XDTIwMDExMzEyMDMxMloXDTI1MTAz
MDEyMDMxMlowggMrMRYwFAYFKoUDZAMSCzE3MzkxMDEwMTQ4MRgwFgYFKoUDZAES
DTEwMzQ3MDA1NjAxNDYxMTAvBgNVBAweKAQTBDUEPQQ1BEAEMAQ7BEwEPQRLBDkA
IAQ0BDgEQAQ1BDoEQgQ+BEAxNTAzBgNVBAseLAQTBD4EOwQ+BDIEPQQ+BDUAIAQ/
BD4ENARABDAENwQ0BDUEOwQ1BD0EOAQ1MYHxMIHuBgNVBAkegeYAMQA4ADcAMwAy
ADIALAAgBBsENQQ9BDgEPQQzBEAEMAQ0BEEEOgQwBE8AIAQ+BDEEOwQwBEEEQgRM
ACwAIARABDAEOQQ+BD0AIAQaBDgEQAQ+BDIEQQQ6BDgEOQAsACAENAQ+BEAEPgQz
BDAAIAQ/BD4ENAAtBDcENAAgBDoAIAQhBDgEPQRPBDIEOAQ9BEEEOgQ4BDwAIAQy
BEsEQQQ+BEIEMAQ8ACAEPgRCACAEMAAvBDQAIAQaBD4EOwQwACwAIAQ3BDQEMAQ9
BDgENQAgADIALAAgBDoEPgRABD8EQwRBACAAMTEnMCUGA1UEBx4eBEAEMAQ5BD4E
PQAgBBoEOARABD4EMgRBBDoEOAQ5MTkwNwYDVQQIHjAANAA3ACAEGwQ1BD0EOAQ9
BDMEQAQwBDQEQQQ6BDAETwAgBD4EMQQ7BDAEQQRCBEwxCzAJBgNVBAYTAlJVMTcw
NQYJKoZIhvcNAQkBFihIanVqdXJqdW5lbkBwaXRwcm9kdWN0LnRlc3Quc3luZXJk
b2NzLnJ1MR8wHQYDVQQqHhYEGAQ7BDAEQAQ4ACAELgRFBDAEPQQ4MRkwFwYDVQQE
HhAEJQROBE4EQAROBD0ENQQ9MTcwNQYJKoZIhvcNAQkCHigANAA3ADAAMwAwADUA
OAA2ADYAOAAvADQANwAwADYAMAAxADAAMAAxMRowGAYIKoUDA4EDAQESDDAwNDcw
MzA1ODY2ODErMCkGA1UECh4iBB4EHgQeACAAIgQfBBgEIgAtBB8EIAQeBBQEIwQa
BCIAIjExMC8GA1UEAx4oBCUETgROBEAETgQ9BDUEPQAgBBgEOwQwBEAEOAAgBC4E
RQQwBD0EODCBqjAhBggqhQMHAQEBAjAVBgkqhQMHAQIBAgEGCCqFAwcBAQIDA4GE
AASBgKOdE+FANMFLKgOiwvolP1pXwxf1XrcSAVx/cBlKg17fD5F8/OqyK6K2I6EI
WiK3NVj8AGPGGMeR80RX9O8Yl811X6cLms9pshkbzAAT9o1sHPTwTbWDs07J+p0g
h6BAdKb/DNFqEiQBUCwSVIGBE1Z2Dpw2Sr0kjaOHLjNPm21/o4IFBjCCBQIwDgYD
VR0PAQH/BAQDAgTwMBwGCSqGSIb3DQEJDwEB/wQMMAowCAYGKoUDAgIVMC8GA1Ud
JQQoMCYGCCsGAQUFBwMCBggrBgEFBQcDBAYHKoUDAicBAQYHKoUDAgIiBjBbBgNV
HSAEVDBSMAkGByqFAwMIZAEwCgYIKoUDAwhkAQIwCgYIKoUDAwhkAQQwCgYIKoUD
AwhkAQwwCgYIKoUDAwhkAQ0wCwYJKoUDAwJkQQ0LMAgGBiqFA2RxATArBgNVHRAE
JDAigA8yMDIwMDExMzEyMDMxMlqBDzIwMjUxMDMwMTIwMzEyWjBjBgUqhQNkcARa
MFgMFFN5bmVyZG9jcy5QS0kuU2lnbmVyDBBTeW5lcmRvY3MuUEtJLkNBDBbQvtGC
0YHRg9GC0YHRgtCy0YPQtdGCDBbQvtGC0YHRg9GC0YHRgtCy0YPQtdGCMAkGA1Ud
EwQCMAAwNAYFKoUDZG8EKwwp0JrRgNC40L/RgtC+0J/RgNC+IENTUCAo0LLQtdGA
0YHQuNGPIDQuMCkwQQYDVR0fBDowODA2oDSgMoYwaHR0cDovL29ydHN2bS5jb21w
Lm5wbzo4OC9jcmwvQ0EtMDItMjAxMi01MTIuY3JsMHoGCCsGAQUFBwEBBG4wbDA8
BggrBgEFBQcwAoYwaHR0cDovL29ydHN2bS5jb21wLm5wbzo4OC9jcnQvQ0EtMDIt
MjAxMi01MTIuY3J0MCwGCCsGAQUFBzABhiBodHRwOi8vY2Euc3luZXJkb2NzLnJ1
L29jc3Avb2NzcDCCApEGA1UdIwSCAogwggKEgBR8CY9OfsSn9KIDxbyXo0TL79eO
q6GCAmGkggJdMIICWTEYMBYGBSqFA2QBEg0xMDMxODAxOTYyMDkyMVkwVwYDVQQL
HlAEHgRCBDQENQQ7ACAEPAQ1BDYEOgQ+BEAEPwQ+BEAEMARCBDgEMgQ9BD4EMwQ+
ACAENAQ+BDoEQwQ8BDUEPQRCBD4EPgQxBD4EQAQ+BEIEMDFHMEUGA1UECR4+BDMA
LgAgBBgENgQ1BDIEQQQ6ACwAIAQ/BDUEQAAuACAEIQQ1BDIENQRABD0ESwQ5ACwA
IAQ0AC4AIAA2ADExFTATBgNVBAceDAQYBDYENQQyBEEEOjE5MDcGA1UECB4wADEA
OAAgBCMENAQ8BEMEQARCBEEEOgQwBE8AIARABDUEQQQ/BEMEMQQ7BDgEOgQwMQsw
CQYDVQQGEwJSVTEjMCEGCSqGSIb3DQEJARYUc3VwcG9ydEBzeW5lcmRvY3MucnUx
GTAXBgNVBCoeEAAyADAAMQAyAC0ANQAxADIxNTAzBgNVBAQeLAQjBCYAIAAxACAE
EwQjBCYAIABEAGUAdgAgAFMAeQBuAGUAcgBkAG8AYwBzMTswOQYJKoZIhvcNAQkC
HiwAMAAwADEAOAAzADUAMAA1ADYAOAAwADkALwAxADgAMwA1ADAANQA2ADgAMDEa
MBgGCCqFAwOBAwEBEgwwMDE4MzUwNTY4MDkxITAfBgNVBAoeGAQeBB4EHgAgBBQE
GAQgBBUEGgQiBCMEHDFHMEUGA1UEAx4+BCMEJgAgADEAIAQTBCMEJgAgAEQAZQB2
ACAAUwB5AG4AZQByAGQAbwBjAHMAIAAyADAAMQAyAC0ANQAxADKCBwcrdgoj3AMw
HQYDVR0OBBYEFLwPbuMdY8QRK2TffbzksiLvVrVOMAwGCCqFAwcBAQMDBQADgYEA
pWa0YZvabqTDIThBGx6+ITWGppsC85SEsySBQ6tlcaszUv4l6YpXPnw446j0dV9c
38xyaqXW2F+6HO7TU/CqVTNb0rqJNVxSR5tVz2JvnfF4lDs1tkcyPjpYzlaMlYfm
u9kw4+UutCCeIH2/dIH87XFHNXo24Jwlfz80CJaGGLkxggZ+MIIGegIBATCCAmYw
ggJZMRgwFgYFKoUDZAESDTEwMzE4MDE5NjIwOTIxWTBXBgNVBAseUAQeBEIENAQ1
BDsAIAQ8BDUENgQ6BD4EQAQ/BD4EQAQwBEIEOAQyBD0EPgQzBD4AIAQ0BD4EOgRD
BDwENQQ9BEIEPgQ+BDEEPgRABD4EQgQwMUcwRQYDVQQJHj4EMwAuACAEGAQ2BDUE
MgRBBDoALAAgBD8ENQRAAC4AIAQhBDUEMgQ1BEAEPQRLBDkALAAgBDQALgAgADYA
MTEVMBMGA1UEBx4MBBgENgQ1BDIEQQQ6MTkwNwYDVQQIHjAAMQA4ACAEIwQ0BDwE
QwRABEIEQQQ6BDAETwAgBEAENQRBBD8EQwQxBDsEOAQ6BDAxCzAJBgNVBAYTAlJV
MSMwIQYJKoZIhvcNAQkBFhRzdXBwb3J0QHN5bmVyZG9jcy5ydTEZMBcGA1UEKh4Q
ADIAMAAxADIALQA1ADEAMjE1MDMGA1UEBB4sBCMEJgAgADIAIAQTBCMEJgAgAEQA
ZQB2ACAAUwB5AG4AZQByAGQAbwBjAHMxOzA5BgkqhkiG9w0BCQIeLAAwADAAMQA4
ADMANQAwADUANgA4ADAAOQAvADEAOAAzADUAMAA1ADYAOAAwMRowGAYIKoUDA4ED
AQESDDAwMTgzNTA1NjgwOTEhMB8GA1UECh4YBB4EHgQeACAEFAQYBCAEFQQaBCIE
IwQcMUcwRQYDVQQDHj4EIwQmACAAMgAgBBMEIwQmACAARABlAHYAIABTAHkAbgBl
AHIAZABvAGMAcwAgADIAMAAxADIALQA1ADEAMgIHBy0wiSyxrjAMBggqhQMHAQEC
AwUAoIIDajAYBgkqhkiG9w0BCQMxCwYJKoZIhvcNAQcBMBwGCSqGSIb3DQEJBTEP
Fw0yMDAxMTMxNjM0MDFaME8GCSqGSIb3DQEJBDFCBEAzOhaOCuAlUOj/Od3qPSuW
f1ZjG11DfPnAUFqUQTEhs49UyeeIW9hIrwQLgpZp/PitGebbOniZBa9lxISkBYga
MIIC3QYLKoZIhvcNAQkQAi8xggLMMIICyDCCAsQwggLAMAoGCCqFAwcBAQIDBEDa
xAtV8FlMh/zMVu4Hl5VYxsD0Wz1H2PrH/9BIN48dieUSmiK0CJD1rQmK+717iMQe
okeAQeQYPdXMCqblJg4LMIICbjCCAmGkggJdMIICWTEYMBYGBSqFA2QBEg0xMDMx
ODAxOTYyMDkyMVkwVwYDVQQLHlAEHgRCBDQENQQ7ACAEPAQ1BDYEOgQ+BEAEPwQ+
BEAEMARCBDgEMgQ9BD4EMwQ+ACAENAQ+BDoEQwQ8BDUEPQRCBD4EPgQxBD4EQAQ+
BEIEMDFHMEUGA1UECR4+BDMALgAgBBgENgQ1BDIEQQQ6ACwAIAQ/BDUEQAAuACAE
IQQ1BDIENQRABD0ESwQ5ACwAIAQ0AC4AIAA2ADExFTATBgNVBAceDAQYBDYENQQy
BEEEOjE5MDcGA1UECB4wADEAOAAgBCMENAQ8BEMEQARCBEEEOgQwBE8AIARABDUE
QQQ/BEMEMQQ7BDgEOgQwMQswCQYDVQQGEwJSVTEjMCEGCSqGSIb3DQEJARYUc3Vw
cG9ydEBzeW5lcmRvY3MucnUxGTAXBgNVBCoeEAAyADAAMQAyAC0ANQAxADIxNTAz
BgNVBAQeLAQjBCYAIAAyACAEEwQjBCYAIABEAGUAdgAgAFMAeQBuAGUAcgBkAG8A
YwBzMTswOQYJKoZIhvcNAQkCHiwAMAAwADEAOAAzADUAMAA1ADYAOAAwADkALwAx
ADgAMwA1ADAANQA2ADgAMDEaMBgGCCqFAwOBAwEBEgwwMDE4MzUwNTY4MDkxITAf
BgNVBAoeGAQeBB4EHgAgBBQEGAQgBBUEGgQiBCMEHDFHMEUGA1UEAx4+BCMEJgAg
ADIAIAQTBCMEJgAgAEQAZQB2ACAAUwB5AG4AZQByAGQAbwBjAHMAIAAyADAAMQAy
AC0ANQAxADICBwctMIkssa4wDAYIKoUDBwEBAQIFAASBgGEKGDYGG6M1/+3MceJp
Fi9F9Ij300P44LbpANYRcOkOC8VZpKiYXsqSu8r7Rthn/KVV6efsgqO4WTiOvNFB
4pl2DuveHyHHQ6Vdmo6/KRmBDS9UHkLoz4OYr0rm4aNNoL6oe3C1N4+ph3pG79xx
dioPkYeH7WW3m7r69fWzc4dAAAAAAAAA</mid:Raw>
					</mid:Sign>
				</mid:Signs>
			</syn:message>
		</syn:SendMessage>
	</soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <SendMessageResponse xmlns="http://synerdocs.ru">
         <SendMessageResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:DocumentIds>
               <a:LocalServerId>
                  <!--ИД документа, который был указан при отправке-->
                  <a:LocalId>51f8-497a-158c-a09f66d8f2f1</a:LocalId>
                  <!--ИД документа, который был присвоен в сервисе-->
                  <a:ServiceId>8500bdd5-b975-481b-aae6-55460da36777</a:ServiceId>
               </a:LocalServerId>
            </a:DocumentIds>
            <a:Log i:nil="true" xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays"/>
            <a:MessageId>78efc124-4ffc-4cca-97b0-cb998c0265da</a:MessageId>
            <a:SentDate>2020-01-14T11:36:42.9784237Z</a:SentDate>
            <a:SignIds>
               <a:LocalServerId>
                  <!--ИД ЭП, который был указан при отправке-->
                  <a:LocalId>78f1-427a-158c-a09f66d8f5f8</a:LocalId>
                  <!--ИД ЭП, который был присвоен в сервисе-->
                  <a:ServiceId>7c0a251f-6d66-4b63-b87f-09b4951662e6</a:ServiceId>
               </a:LocalServerId>
            </a:SignIds>
         </SendMessageResult>
      </SendMessageResponse>
   </s:Body>
</s:Envelope>
```