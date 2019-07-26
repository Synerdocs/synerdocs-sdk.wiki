Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:arr="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
    <soapenv:Header/>
    <soapenv:Body>
        <syn:GetDocumentEntries>
            <syn:authToken>d248da34-215a-4bb9-b812-afcf96ee7c61</syn:authToken>
            <syn:options>
                <mid:BoxTo>2280698779674c218a25654ae9588595@synerdocs.ru</mid:BoxTo>
            </syn:options>
        </syn:GetDocumentEntries>
    </soapenv:Body>
</soapenv:Envelope>
```
Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetDocumentEntriesResponse xmlns="http://synerdocs.ru">
         <GetDocumentEntriesResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Items>
               <a:DocumentEntryItem>
                  <a:AvailableOperations>4749</a:AvailableOperations>
                  <a:Comment i:nil="true"/>
                  <a:CustomField i:nil="true"/>
                  <a:Date i:nil="true"/>
                  <a:DocumentFlowStatusDescription>
                     <a:AdditionalStatus>Отправлен без подписи</a:AdditionalStatus>
                     <a:AdditionalStatuses xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
                        <b:string>Отправлен без подписи</b:string>
                     </a:AdditionalStatuses>
                     <a:Status>Требуется подпись</a:Status>
                  </a:DocumentFlowStatusDescription>
                  <a:DocumentId>ff605dbb-1054-4592-8fb0-839ae3b38ec1</a:DocumentId>
                  <a:DocumentTags/>
                  <a:DocumentType>Untyped</a:DocumentType>
                  <a:DocumentTypeEnum>
                     <a:Code>0</a:Code>
                     <a:Description>Неформализованный</a:Description>
                     <a:Name>Untyped</a:Name>
                  </a:DocumentTypeEnum>
                  <a:DocumentTypeInfo>
                     <a:DocumentType>
                        <a:Code>0</a:Code>
                        <a:Description>Неформализованный</a:Description>
                        <a:Name>Untyped</a:Name>
                     </a:DocumentType>
                     <a:Purposes/>
                     <a:UntypedKind i:nil="true"/>
                     <a:VersionNumber i:nil="true"/>
                  </a:DocumentTypeInfo>
                  <a:FlowType>SentUnsigned</a:FlowType>
                  <a:Flows>
                     <a:DocumentFlow>
                        <a:Comment i:nil="true"/>
                        <a:FlowDate>2019-07-25T05:48:07.2135353</a:FlowDate>
                        <a:FlowType>SentUnsigned</a:FlowType>
                        <a:Id>04b641e9-a740-400a-b986-86abb0ce7f19</a:Id>
                        <a:ReceiveDate i:nil="true"/>
                        <a:RecipientDepartment>
                           <a:AdditionalInfo>Вся организация</a:AdditionalInfo>
                           <a:Code>0</a:Code>
                           <a:Id>b259656a-6c16-4773-af26-fb5f16f470d0</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp>725045061</a:Kpp>
                           <a:Name>Головное подразделение</a:Name>
                           <a:OrganizationId>6038</a:OrganizationId>
                           <a:ParentId i:nil="true"/>
                        </a:RecipientDepartment>
                        <a:RecipientOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>2280698779674c218a25654ae9588595@synerdocs.ru</a:BoxAddress>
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
                           <a:Ifns i:nil="true"/>
                           <a:Inn>4977053894</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>725045061</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ПАО "Лапа"</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ПАО "Лапа"</a:Name>
                           <a:Ogrn>1176425809922</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6038</a:OrganizationId>
                           <a:OrganizationStatus>Active</a:OrganizationStatus>
                           <a:OrganizationType>LegalEntity</a:OrganizationType>
                           <a:RoamingPackageRecipientId i:nil="true"/>
                           <a:ServiceCode i:nil="true"/>
                           <a:ServiceReglamentAccepted>false</a:ServiceReglamentAccepted>
                           <a:SimpleSignatureRegulationAccepted>false</a:SimpleSignatureRegulationAccepted>
                           <a:State i:nil="true"/>
                           <a:StateRegistrationCert i:nil="true"/>
                           <a:Tel i:nil="true"/>
                           <a:Version>0</a:Version>
                        </a:RecipientOrganization>
                        <a:RecipientRoles/>
                        <a:RecipientSign i:nil="true"/>
                        <a:RecipientSimpleSignature i:nil="true"/>
                        <a:RecipientStatus>SignRequested</a:RecipientStatus>
                        <a:RecipientUser i:nil="true"/>
                        <a:RejectDate i:nil="true"/>
                        <a:SenderDepartment>
                           <a:AdditionalInfo>Вся организация</a:AdditionalInfo>
                           <a:Code>0</a:Code>
                           <a:Id>188e4486-85b4-4d38-a495-a64a4f0667dd</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp>770401001</a:Kpp>
                           <a:Name>Головное подразделение</a:Name>
                           <a:OrganizationId>6037</a:OrganizationId>
                           <a:ParentId i:nil="true"/>
                        </a:SenderDepartment>
                        <a:SenderOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>38a0aa4d84364d088ac334f87623e242@synerdocs.ru</a:BoxAddress>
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
                           <a:Ifns i:nil="true"/>
                           <a:Inn>7704370547</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>770401001</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ОБЩЕСТВО С ОГРАНИЧЕННОЙ ОТВЕТСТВЕННОСТЬЮ МИКРОКРЕДИТНАЯ КОМПАНИЯ "АПЛАН"</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ООО МКК "А-ПЛАН"</a:Name>
                           <a:Ogrn>1167746827082</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6037</a:OrganizationId>
                           <a:OrganizationStatus>Active</a:OrganizationStatus>
                           <a:OrganizationType>LegalEntity</a:OrganizationType>
                           <a:RoamingPackageRecipientId i:nil="true"/>
                           <a:ServiceCode i:nil="true"/>
                           <a:ServiceReglamentAccepted>false</a:ServiceReglamentAccepted>
                           <a:SimpleSignatureRegulationAccepted>false</a:SimpleSignatureRegulationAccepted>
                           <a:State i:nil="true"/>
                           <a:StateRegistrationCert i:nil="true"/>
                           <a:Tel i:nil="true"/>
                           <a:Version>0</a:Version>
                        </a:SenderOrganization>
                        <a:SenderSign i:nil="true"/>
                        <a:SenderSimpleSignature i:nil="true"/>
                        <a:SenderStatus>SentUnsigned</a:SenderStatus>
                        <a:SignDate i:nil="true"/>
                     </a:DocumentFlow>
                  </a:Flows>
                  <a:FromDepartmentId>188e4486-85b4-4d38-a495-a64a4f0667dd</a:FromDepartmentId>
                  <a:FromDepartmentName>Головное подразделение</a:FromDepartmentName>
                  <a:FromOrganizationName>ООО МКК "А-ПЛАН"</a:FromOrganizationName>
                  <a:HasRelatedDocuments>false</a:HasRelatedDocuments>
                  <a:Id>0986ab7d-6bce-4334-99ff-7dfc04bbbc2c</a:Id>
                  <a:MessageFrom>38a0aa4d84364d088ac334f87623e242@synerdocs.ru</a:MessageFrom>
                  <a:MessageId>77e35166-ba59-4f09-93ce-7a2975d1d907</a:MessageId>
                  <a:MultiStatus i:nil="true"/>
                  <a:Name>Unsigned</a:Name>
                  <a:Nds i:nil="true"/>
                  <a:NeedReceipt>false</a:NeedReceipt>
                  <a:NeedSign>true</a:NeedSign>
                  <a:Number i:nil="true"/>
                  <a:Recipients/>
                  <a:RevocationStatus>NoRevocation</a:RevocationStatus>
                  <a:SentDate>2019-07-25T05:48:07.2135353</a:SentDate>
                  <a:Status i:type="a:UntypedDocumentFlowStatus">
                     <a:AdditionalStatus>Без подписи</a:AdditionalStatus>
                     <a:DeliveryStatus>SentToRecipient</a:DeliveryStatus>
                     <a:SignStatus>WaitingForSign</a:SignStatus>
                  </a:Status>
                  <a:Sum i:nil="true"/>
                  <a:Tags/>
                  <a:UntypedKind i:nil="true"/>
               </a:DocumentEntryItem>
            </a:Items>
            <a:Total>1</a:Total>
         </GetDocumentEntriesResult>
      </GetDocumentEntriesResponse>
   </s:Body>
</s:Envelope>
```