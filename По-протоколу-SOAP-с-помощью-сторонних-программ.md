## Содержание
- [Авторизация в сервисе по логину и паролю](#a1)
- [Получение внутреннего адреса электронной почты организации](#a2)
- [Получение внутреннего адреса электронной почты контрагента](#a3)
- [Получение списка входящих документов](#a4)
- [Сложный запрос с фильтрацией на получение списка входящих документов](#a5)
- [Получение списка исходящих документов](#a6)
- [Получение архива ДО по конкретному документу без информационных квитанций](#a7)
- [Получение архива ДО по конкретному документу с информационными квитанциями](#a8)
- [Сохранение архива документооборота по документу на диск](#a9)

### <a name="a1"></a>Авторизация в сервисе по логину и паролю
Метод: **Authenticate** \
В полях "_syn:login_" и "_syn:password_" указываем свои личные логин и пароль в сервисе Synerdocs.
> Запрос
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
   xmlns:syn="http://synerdocs.ru">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:Authenticate>
         <syn:login>testlogin</syn:login>
         <syn:password>testpass</syn:password>
      </syn:Authenticate>
   </soapenv:Body>
</soapenv:Envelope>
```
> Ответ
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <AuthenticateResponse xmlns="http://synerdocs.ru">
         <AuthenticateResult>36739f2b-acbd-47cf-addc-9970aa22e04d</AuthenticateResult>
      </AuthenticateResponse>
   </s:Body>
</s:Envelope>
```
В ответе должен содержаться токен авторизации в виде GUID (поле "_AuthenticateResult_"). \
Ссылка на документацию в справочной системе: https://club.directum.ru/webhelp/synerdocs/index.html?om_authenticate_poluchenie_tokena_pri_avtorizacii_po_parolyu.htm

### <a name="a2"></a>Получение внутреннего адреса электронной почты организации
Метод: **GetBoxes** \
В поле "_syn:authToken_" указываем токен авторизации, полученный при авторизации на предыдущем этапе.
> Запрос
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
   xmlns:syn="http://synerdocs.ru">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetBoxes>
         <syn:authToken>36739f2b-acbd-47cf-addc-9970aa22e04d</syn:authToken>
      </syn:GetBoxes>
   </soapenv:Body>
</soapenv:Envelope>
```
> Ответ
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetBoxesResponse xmlns="http://synerdocs.ru">
         <GetBoxesResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel"
            xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:BoxInfo>
               <a:Address>723ef57206ff4cae837c5f0c856d56b8@synerdocs.ru</a:Address>
               <a:Inn>7928034598</a:Inn>
               <a:InvoiceReglamentAccepted>true</a:InvoiceReglamentAccepted>
               <a:InvoiceUserReglamentAccepted>true</a:InvoiceUserReglamentAccepted>
               <a:Kpp>817144269</a:Kpp>
               <a:Name>ООО "Уральские моноблоки"</a:Name>
               <a:OrganizationId>6</a:OrganizationId>
               <a:OrganizationName>ООО "Уральские моноблоки"</a:OrganizationName>
               <a:OrganizationType>LegalEntity</a:OrganizationType>
               <a:ServiceReglamentAccepted>true</a:ServiceReglamentAccepted>
               <a:SubscriberId>ca4406e6-cde6-4c52-abe5-1c055b8c49a7</a:SubscriberId>
            </a:BoxInfo>
            <a:BoxInfo>
               <!--......-->
            </a:BoxInfo>
         </GetBoxesResult>
      </GetBoxesResponse>
   </s:Body>
</s:Envelope>
```
В ответе должен содержаться внутренний адрес электронной почты вашей организации (поле "_a:Address_"). \
Возможно, в ответе будет указано несколько организаций, - выберите ту, которая вас интересует по полю "_a:OrganizationName_". \
В примере указаны тестовые данные. \
Ссылка на документацию в справочной системе: https://club.directum.ru/webhelp/synerdocs/index.html?om_getboxes_poluchenie_informacii_o_dostupnyh_yaschikah.htm

### <a name="a3"></a>Получение внутреннего адреса электронной почты контрагента
Метод: **GetOrganizationBy** \
Указываем поля: токен авторизации "_syn:authToken_", внутренний адрес электронной почты вашей организации "_syn:boxId_" и ИНН контрагента "_mid:Inn_".
> Запрос
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
   xmlns:syn="http://synerdocs.ru"
   xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetOrganizationBy>
         <syn:authToken>36739f2b-acbd-47cf-addc-9970aa22e04d</syn:authToken>
         <syn:boxId>723ef57206ff4cae837c5f0c856d56b8@synerdocs.ru</syn:boxId>
         <syn:criteria>ByInnKpp</syn:criteria>
         <syn:values>
            <mid:Inn>9196397883</mid:Inn>
         </syn:values>
      </syn:GetOrganizationBy>
   </soapenv:Body>
</soapenv:Envelope>
```
> Ответ
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetOrganizationByResponse xmlns="http://synerdocs.ru">
         <GetOrganizationByResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel"
            xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <!--......-->
            <a:BoxAddress>4450db7a14c84c6cb5cf4eaf0c7f20dd@synerdocs.ru</a:BoxAddress>
            <!--......-->
            <a:Inn>9196397883</a:Inn>
            <!--......-->
            <a:Kpp>498501941</a:Kpp>
            <!--......-->
            <a:LegalName>ООО "Веселый молочник"</a:LegalName>
            <!--......-->
         </GetOrganizationByResult>
      </GetOrganizationByResponse>
   </s:Body>
</s:Envelope>
```
Поле "_a:BoxAddress_" содержит внутренний адрес электронной почты контрагента. \
Контрагента можно найти и по другим полям, - смотрите "_Критерий для выборки информации об организации_" в документации. \
Ссылка на документацию в справочной системе: https://club.directum.ru/webhelp/synerdocs/index.html?om_getorganizationby_poluchenie_informacii_ob_organizacii.htm

### <a name="a4"></a>Получение списка входящих документов
Метод: **GetDocumentEntries** \
В запросе указываем поля: токен авторизации "_syn:authToken_" и внутренний адрес электронной почты организации "_mid:BoxTo_". \
Вы можете указать удобное значение параметра "_mid:Max_", но не более 1000.
> Запрос
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
   xmlns:syn="http://synerdocs.ru"
   xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel"
   xmlns:arr="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetDocumentEntries>
         <syn:authToken>36739f2b-acbd-47cf-addc-9970aa22e04d</syn:authToken>
         <syn:options>
            <mid:BoxTo>723ef57206ff4cae837c5f0c856d56b8@synerdocs.ru</mid:BoxTo>
            <mid:First>0</mid:First>
            <mid:Max>100</mid:Max>
         </syn:options>
      </syn:GetDocumentEntries>
   </soapenv:Body>
</soapenv:Envelope>
```
Если у вас больше документов, чем указано в "_mid:Max_", то вам придётся организовать в цикле постраничный вывод документов с помощью указания параметра "_mid:First_". Индекс начинается с _0_.
> Запрос второй страницы
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
   xmlns:syn="http://synerdocs.ru"
   xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel"
   xmlns:arr="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetDocumentEntries>
         <syn:authToken>36739f2b-acbd-47cf-addc-9970aa22e04d</syn:authToken>
         <syn:options>
            <mid:BoxTo>723ef57206ff4cae837c5f0c856d56b8@synerdocs.ru</mid:BoxTo>
            <mid:First>100</mid:First>
            <mid:Max>100</mid:Max>
         </syn:options>
      </syn:GetDocumentEntries>
   </soapenv:Body>
</soapenv:Envelope>
```
> Ответ
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetDocumentEntriesResponse xmlns="http://synerdocs.ru">
         <GetDocumentEntriesResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel"
            xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Items>
               <a:DocumentEntryItem>
                  <a:AvailableOperations>227274</a:AvailableOperations>
                  <!--......-->
                  <a:DocumentId>d0faa4be-39ce-4059-8424-ddd236770f52</a:DocumentId>
                  <!--......-->
                  <a:Name>Cчет-фактура № 820 СЧФ от 01.02.2003</a:Name>
                  <!--......-->
               </a:DocumentEntryItem>
               <a:DocumentEntryItem>
                  <!--......-->
               </a:DocumentEntryItem>
            </a:Items>
            <a:Total>2</a:Total>
         </GetDocumentEntriesResult>
      </GetDocumentEntriesResponse>
   </s:Body>
</s:Envelope>
```
В ответе будет содержаться список входящих документов. Нас интересует поле "_a:DocumentId_", - это идентификатор документа в виде GUID. \
В поле "_a:Total_" указано общее количество документов, найденных по указанным параметрам фильтрации без учета параметров "_First_" и "_Max_". \
Ссылка на документацию в справочной системе: https://club.directum.ru/webhelp/synerdocs/index.html?om_getdocumententries_poluchit_spisok_vhozhdenii_dokumentov.htm

В запросе можно указать и другие параметры фильтрации, аналогично параметрам "_First_" и "_Max_". \
Подробнее вы можете прочитать про них по ссылке: https://club.directum.ru/webhelp/synerdocs/index.html?om_documentlistoptions_parametry_formirovaniia_spiska_dokumentov.htm

### <a name="a5"></a>Сложный запрос с фильтрацией на получение списка входящих документов
Для примера, давайте получим 3 документа, пропустив первые 2, из входящих документов для нашего контрагента "_ООО Веселый молочник_", причем документы, созданные с 21 марта 2021 года по 8 апреля 2021 года включительно по московскому времени. \
Для этого сначала получим внутренний адрес электронной почты нашего контрагента, - смотрите пункт "_Получение внутреннего адреса электронной почты контрагента_". \
В приведенном ниже примере - это "4450db7a14c84c6cb5cf4eaf0c7f20dd@synerdocs.ru". \
Теперь составим запрос на получение списка документов с указанными параметрами фильтрации.
> Запрос
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
   xmlns:syn="http://synerdocs.ru"
   xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel"
   xmlns:arr="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetDocumentEntries>
         <syn:authToken>36739f2b-acbd-47cf-addc-9970aa22e04d</syn:authToken>
         <syn:options>
            <mid:BoxFrom>723ef57206ff4cae837c5f0c856d56b8@synerdocs.ru</mid:BoxFrom>
            <mid:ContragentBoxIds>
               <arr:string>4450db7a14c84c6cb5cf4eaf0c7f20dd@synerdocs.ru</arr:string>
            </mid:ContragentBoxIds>
            <mid:DocumentDateFrom>2021-03-21T00:00:00+03:00</mid:DocumentDateFrom>
            <mid:DocumentDateTo>2021-04-09T00:00:00+03:00</mid:DocumentDateTo>
            <mid:First>2</mid:First>
            <mid:Max>3</mid:Max>
         </syn:options>
      </syn:GetDocumentEntries>
   </soapenv:Body>
</soapenv:Envelope>
```
Ответ аналогичен предыдущему пункту.

### <a name="a6"></a>Получение списка исходящих документов
Метод: **GetDocumentEntries** \
Аналогично предыдущему шагу, но тут указываем поле "_mid:BoxFrom_".
> Запрос
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
   xmlns:syn="http://synerdocs.ru"
   xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel"
   xmlns:arr="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetDocumentEntries>
         <syn:authToken>36739f2b-acbd-47cf-addc-9970aa22e04d</syn:authToken>
         <syn:options>
            <mid:BoxFrom>723ef57206ff4cae837c5f0c856d56b8@synerdocs.ru</mid:BoxFrom>
            <mid:First>0</mid:First>
            <mid:Max>100</mid:Max>
         </syn:options>
      </syn:GetDocumentEntries>
   </soapenv:Body>
</soapenv:Envelope>
```
> Ответ
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetDocumentEntriesResponse xmlns="http://synerdocs.ru">
         <GetDocumentEntriesResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel"
            xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Items>
               <a:DocumentEntryItem>
                  <!--......-->
               </a:DocumentEntryItem>
               <a:DocumentEntryItem>
                  <!--......-->
               </a:DocumentEntryItem>
               <a:DocumentEntryItem>
                  <!--......-->
               </a:DocumentEntryItem>
            </a:Items>
            <a:Total>3</a:Total>
         </GetDocumentEntriesResult>
      </GetDocumentEntriesResponse>
   </s:Body>
</s:Envelope>
```
Ссылка на документацию в справочной системе: https://club.directum.ru/webhelp/synerdocs/index.html?om_getdocumententries_poluchit_spisok_vhozhdenii_dokumentov.htm

### <a name="a7"></a>Получение архива ДО по конкретному документу без информационных квитанций
Метод: **DownloadDocumentFlowArchiveWithoutInformationReceipt** \
Выполняем этот этап для всех документов, полученных на двух предыдущих этапах. \
Указываем поля: токен авторизации "_syn:authToken_", внутренний адрес электронной почты организации "_syn:boxId_" и идентификатор документа "_syn:documentId_".
> Запрос
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
   xmlns:syn="http://synerdocs.ru">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:DownloadDocumentFlowArchiveWithoutInformationReceipt>
         <syn:authToken>36739f2b-acbd-47cf-addc-9970aa22e04d</syn:authToken>
         <syn:boxId>723ef57206ff4cae837c5f0c856d56b8@synerdocs.ru</syn:boxId>
         <syn:documentId>d0faa4be-39ce-4059-8424-ddd236770f52</syn:documentId>
      </syn:DownloadDocumentFlowArchiveWithoutInformationReceipt>
   </soapenv:Body>
</soapenv:Envelope>
```
> Ответ
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <DownloadDocumentFlowArchiveWithoutInformationReceiptResponse xmlns="http://synerdocs.ru">
         <DownloadDocumentFlowArchiveWithoutInformationReceiptResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel"
            xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Content>UEsDBBQAAAAIAJ ...... APwQEAAAA</a:Content>
            <a:Name>Документооборот документа Cчет-фактура № 820 СЧФ от 01.02.2003.zip</a:Name>
         </DownloadDocumentFlowArchiveWithoutInformationReceiptResult>
      </DownloadDocumentFlowArchiveWithoutInformationReceiptResponse>
   </s:Body>
</s:Envelope>
```
В ответе содержится контент архива документооборота "_a:Content_", закодированный в кодировке _Base64_, и имя файла архива "_a:Name_". \
Ссылка на документацию в справочной системе: https://club.directum.ru/webhelp/synerdocs/index.html?om_downloaddocumentflowarchive_poluchit_arhiv_s_failami_tcepochki_dokumentooborota.htm

### <a name="a8"></a>Получение архива ДО по конкретному документу с информационными квитанциями
Метод: **DownloadDocumentFlowArchive** \
Выполняем этот этап для всех документов, полученных на двух предыдущих этапах. \
Указываем поля: токен авторизации "_syn:authToken_", внутренний адрес электронной почты организации "_syn:boxId_" и идентификатор документа "_syn:documentId_".
> Запрос
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"
   xmlns:syn="http://synerdocs.ru">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:DownloadDocumentFlowArchive>
         <syn:authToken>36739f2b-acbd-47cf-addc-9970aa22e04d</syn:authToken>
         <syn:boxId>723ef57206ff4cae837c5f0c856d56b8@synerdocs.ru</syn:boxId>
         <syn:documentId>d0faa4be-39ce-4059-8424-ddd236770f52</syn:documentId>
      </syn:DownloadDocumentFlowArchive>
   </soapenv:Body>
</soapenv:Envelope>
```
> Ответ
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <DownloadDocumentFlowArchiveResponse xmlns="http://synerdocs.ru">
         <DownloadDocumentFlowArchiveResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel"
            xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Content>UEsDBBQAAAAIAJ ...... APwQEAAAA</a:Content>
            <a:Name>Документооборот документа Cчет-фактура № 820 СЧФ от 01.02.2003.zip</a:Name>
         </DownloadDocumentFlowArchiveResult>
      </DownloadDocumentFlowArchiveResponse>
   </s:Body>
</s:Envelope>
```
В ответе содержится контент архива документооборота "_a:Content_", закодированный в кодировке _Base64_, и имя файла архива "_a:Name_". \
Ссылка на документацию в справочной системе: https://club.directum.ru/webhelp/synerdocs/index.html?om_downloaddocumentflowarchive_poluchit_arhiv_s_failami_tcepochki_dokumentooborota.htm

Выгрузка документа с информационной квитанцией занимает примерно на 15% больше времени, чем без нее, что может быть значительно при большом количестве выгружаемых документов. \
Вы можете сами решить, нужна ли она вам, ознакомившись с содержанием информационной квитанции в нашей справочной системе: https://club.directum.ru/webhelp/synerdocs/index.html?rp_informazionnaya_kvitanzia.htm

### <a name="a9"></a>Сохранение архива документооборота по документу на диск
Метод: отсутствует \
Завершающий этап, на котором контент раскодируется и сохраняется на диск в виде файла с расширением zip. \
Можно использовать как приведенные скрипты на одном из языков программирования, так и сторонние онлайн-сервисы, такие как https://emn178.github.io/online-tools/base64_decode_file.html \
У вас процесс может быть построен по-другому.
> C#
```C#
var path = @"C:\archive\Документооборот документа Cчет-фактура № 820 СЧФ от 01.02.2003.zip";
var content = @"UEsDBBQAAAAIAJ ...... APwQEAAAA";
File.WriteAllBytes(path, Convert.FromBase64String(content));
```
> PowerShell
```powershell
$path = "C:\archive\Документооборот документа Cчет-фактура № 820 СЧФ от 01.02.2003.zip"
$content = "UEsDBBQAAAAIAJ ...... APwQEAAAA"
[System.IO.File]::WriteAllBytes($path, [System.Convert]::FromBase64String($content));
```
> Bash
```bash
echo "UEsDBBQAAAAIAJ ...... APwQEAAAA" | base64 --decode > "Документооборот документа Cчет-фактура № 820 СЧФ от 01.02.2003.zip"
```

Внутри этого zip-архива содержатся основной документ, подписи к нему, его печатная форма в pdf-формате, служебные документы и, опционально, информационные квитанции.
