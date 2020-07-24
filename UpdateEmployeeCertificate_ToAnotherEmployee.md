Запрос:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
  <s:Header/>
    
  <s:Body>
    <UpdateEmployeeCertificate xmlns="http://synerdocs.ru">
      <credentials xmlns:d4p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
        <d4p1:AuthToken>08df4470-9fda-4d92-9df5-d9aaf12f6d67</d4p1:AuthToken>
        <d4p1:BoxAddress>80aad4f7a1d046a6a669d81493f14316@synerdocs.ru</d4p1:BoxAddress>
      </credentials>
      <request xmlns:d4p1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance" i:type="d4p1:EmployeeCertificateUpdatingRequest">
        <d4p1:CertificateRaw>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</d4p1:CertificateRaw>
        <d4p1:EmployeeId>d0e4f3d6-dbf6-47af-96e8-0ab44629a40d</d4p1:EmployeeId>
      </request>
    </UpdateEmployeeCertificate>
  </s:Body>
</s:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <UpdateEmployeeCertificateResponse xmlns="http://synerdocs.ru">
         <UpdateEmployeeCertificateResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Status>
               <a:Code>0</a:Code>
               <a:Description>Операция выполнена успешно</a:Description>
               <a:Name>Success</a:Name>
            </a:Status>
            <a:ValidationResult>
               <a:Fields>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Проверка на отзыв по СОС</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Срок действия</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>ИНН</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>SubjectSignTool</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>IssuerSignTool</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>AuthorityKeyIdentifier</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>KeyUsage</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>ExtendedKeyUsage</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>CertificatePolicies</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Единая зона доверия</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Версия</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Номер</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Алгоритм подписи: корректность</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Алгоритм ключа: соответствие ГОСТ</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Алгоритм подписи: соответствие ГОСТ</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Срок действия: дата начала</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Срок действия: дата окончания</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Открытый ключ</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Issuer: Common Name</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Issuer: ОГРН</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Issuer: ИНН</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text>Отсутствует</a:Text>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Issuer: СНИЛС</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Issuer: Код страны</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Issuer: Регион РФ</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Issuer: Город (населенный пункт)</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Issuer: Наименование организации</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Issuer: Подразделение организации</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Subject: Common Name</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Subject: ОГРН</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Subject: ИНН</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Subject: СНИЛС</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Subject: Код страны</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Subject: Регион РФ</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Subject: Город (населенный пункт)</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Subject: Наименование организации</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Subject: Подразделение организации</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Subject: Должность</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
                  <a:ModelValidationResult>
                     <a:Fields i:nil="true"/>
                     <a:Messages>
                        <a:ModelValidationMessage>
                           <a:Category>
                              <a:Code>0</a:Code>
                              <a:Description>Неизвестная категория</a:Description>
                              <a:Name>Unknown</a:Name>
                           </a:Category>
                           <a:Status>
                              <a:Code>0</a:Code>
                              <a:Description>Успешная проверка</a:Description>
                              <a:Name>Success</a:Name>
                           </a:Status>
                           <a:Text i:nil="true"/>
                        </a:ModelValidationMessage>
                     </a:Messages>
                     <a:Name>Субъект</a:Name>
                     <a:Status>
                        <a:Code>0</a:Code>
                        <a:Description>Успешная проверка</a:Description>
                        <a:Name>Success</a:Name>
                     </a:Status>
                  </a:ModelValidationResult>
               </a:Fields>
               <a:Messages i:nil="true"/>
               <a:Name i:nil="true"/>
               <a:Status>
                  <a:Code>0</a:Code>
                  <a:Description>Успешная проверка</a:Description>
                  <a:Name>Success</a:Name>
               </a:Status>
            </a:ValidationResult>
         </UpdateEmployeeCertificateResult>
      </UpdateEmployeeCertificateResponse>
   </s:Body>
</s:Envelope>
```