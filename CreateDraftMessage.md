Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" 
    xmlns:syn="http://synerdocs.ru" 
    xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel">
    <soapenv:Header/>
    <soapenv:Body>
        <syn:CreateDraftMessage>
            <!--Токен аутентификации-->
            <syn:authToken>1cee4786-1658-4fb9-8921-38c4b6af0c59</syn:authToken>
            <syn:draftMessage>
                <mid:Documents>
                    <mid:DraftDocument>
                        <!--Карточка документа. Содержит дополнительную информацию о неформализованном документе. Представляет их себя xml-файл в кодировке BASE64-->
                        <mid:Card>PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0id2luZG93cy0xMjUxIj8+DQo8yuDw8u736uAgyOTU4OnrPSJXQl9ET0NDQVJEXzE5MDIyMDIwXzQ3Njk2NjAyLTQ2ZGMtNDI4OC1iZDc5LWY2MTViMGNiNmFmYyIgwuXw8dTu8Ow9IjEuMDAiIHhtbG5zPSJodHRwOi8vc3luZXJkb2NzLnJ1L2NhcmRzY2hlbWFzL3N5bmVyZG9jc19kb2N1bWVudF9jYXJkX3diLnhzZCI+DQogIDzE7urz7OXt8iDS6O/E7uo9IsLt8/Lw5e3t5eUg7+Xw5ezl+eXt6OUiIM3u7OXwxO7qPSIxMjEzIiDE4PLgxO7qPSIxOS4wMi4yMDIwIiDR8+zs4D0iMTAwMDAwMDAwIiAvPg0KPC/K4PDy7vfq4D4=</mid:Card>
                        <!--Контент документа в кодировке BASE64-->
                        <mid:Content>PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0idXRmLTgiPz4NCjzK4PDy7vfq4CDI5NTg6es9Isjk1ODp6zEiIM3g6OzE7uo9ImV4YW1wbGUucGRmIiDC5fDx1O7w7D0iMS4wMCIgeG1sbnM9Imh0dHA6Ly9zeW5lcmRvY3MucnUvY2FyZHNjaGVtYXMvc3luZXJkb2NzX2RvY3VtZW50X2NhcmRfd2IueHNkIj4NCiAgPMTu6vPs5e3yINLo78Tu6j0iwu3z8vDl7e3l5SDv5fDl7OX55e3o5SIgze7s5fDE7uo9IjEiIMTg8uDE7uo9IjE5LjAyLjIwMjAiINHz7OzgPSIxMDAwMDAwIj4NCiAgICA80+/u6+3u7O735e3t++nR7vLw8+Tt6Oog1ODs6Ovo/z0iyOLg7e7iIiDI7P89Isji4O0iIM7y9+Xx8uLuPSLI4uDt7uLo9yIgLz4NCiAgICA8ysTu4+7i7vDzIM3u7OXwPSIxNTQyIiDE4PLgPSIxOS4wMi4yMDIwIiAvPg0KICA8L8Tu6vPs5e3yPg0KPC/K4PDy7vfq4D4=</mid:Content>
                        <!--Наименование файла-->
                        <mid:FileName>example.pdf</mid:FileName>
                        <!--Наименование документа которое отобразится в сервисе-->
                        <mid:Name>example.pdf</mid:Name>
                        <!--Признак необходимости подписания документа-->
                        <mid:NeedSign>true</mid:NeedSign>
                        <!--Вид неформализованного документа-->
                        <mid:UntypedKind>Внутреннее перемещение</mid:UntypedKind>
                    </mid:DraftDocument>
                </mid:Documents>
                <!--Ящик организации-отправителя-->
                <mid:SenderBoxId>1374971207bc4c6bb74d6276e1970ef5@synerdocs.ru</mid:SenderBoxId>
            </syn:draftMessage>
        </syn:CreateDraftMessage>
    </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <CreateDraftMessageResponse xmlns="http://synerdocs.ru">
         <CreateDraftMessageResult>178bcdd6-4174-4b20-adb9-735f21c33fe0</CreateDraftMessageResult>
      </CreateDraftMessageResponse>
   </s:Body>
</s:Envelope>
```