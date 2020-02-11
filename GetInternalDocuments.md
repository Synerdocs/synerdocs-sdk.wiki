Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:arr="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetInternalDocuments>
         <!--Токен полученный методом Authenticate-->
         <syn:authToken>be5f39ee-4e9c-4c00-989c-0d617b3f685a</syn:authToken>
         <syn:options>
            <!--Ящик организации-->
            <mid:BoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</mid:BoxId>
            <mid:RecipientDepartmentIds>
               <!--ИД подразделения-получателя-->
               <arr:string>789a5e1c-0ea5-4573-bd1d-664e189a3cf1</arr:string>
            </mid:RecipientDepartmentIds>
            <mid:SenderDepartmentIds>
               <!--ИД подразделения-отправителя-->
               <arr:string>d22da680-5f7c-49ea-9d48-02ffc7318664</arr:string>        
            </mid:SenderDepartmentIds>
         </syn:options>
      </syn:GetInternalDocuments>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetInternalDocumentsResponse xmlns="http://synerdocs.ru">
         <GetInternalDocumentsResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Items>
               <a:DocumentEntryItem>
                  <a:AvailableOperations>8394701</a:AvailableOperations>
                  <a:Comment i:nil="true"/>
                  <a:CustomField i:nil="true"/>
                  <a:Date i:nil="true"/>
                  <a:DocumentFlowParticipants>
                     <a:DocumentFlowParticipantShortInfo>
                        <a:BoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxId>
                        <a:DepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</a:DepartmentId>
                        <a:Roles/>
                     </a:DocumentFlowParticipantShortInfo>
                     <a:DocumentFlowParticipantShortInfo>
                        <a:BoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxId>
                        <a:DepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</a:DepartmentId>
                        <a:Roles/>
                     </a:DocumentFlowParticipantShortInfo>
                  </a:DocumentFlowParticipants>
                  <a:DocumentFlowStatusDescription i:nil="true"/>
                  <a:DocumentId>f8d595d4-d744-4bda-9218-b23f8ed404bd</a:DocumentId>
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
                  <a:FlowType>SentInternal</a:FlowType>
                  <a:Flows>
                     <a:DocumentFlow>
                        <a:Comment i:nil="true"/>
                        <a:FlowDate>2020-02-08T10:53:28.0815088</a:FlowDate>
                        <a:FlowType>SentInternal</a:FlowType>
                        <a:Id>8fba1a52-c76a-4b22-bfbe-be59cc356e88</a:Id>
                        <a:ReceiveDate i:nil="true"/>
                        <a:RecipientDepartment>
                           <a:AdditionalInfo i:nil="true"/>
                           <a:Code>sklad0001</a:Code>
                           <a:Id>d22da680-5f7c-49ea-9d48-02ffc7318664</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp i:nil="true"/>
                           <a:Name>Склад</a:Name>
                           <a:OrganizationId>6400</a:OrganizationId>
                           <a:ParentId>1b6578f6-88eb-44b9-9663-c6788bb92692</a:ParentId>
                        </a:RecipientDepartment>
                        <a:RecipientOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxAddress>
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
                           <a:Inn>3655121717</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>342845795</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ООО Доверие</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ООО Доверие</a:Name>
                           <a:Ogrn>5188254672524</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6400</a:OrganizationId>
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
                           <a:AdditionalInfo i:nil="true"/>
                           <a:Code>sklad0001</a:Code>
                           <a:Id>d22da680-5f7c-49ea-9d48-02ffc7318664</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp i:nil="true"/>
                           <a:Name>Склад</a:Name>
                           <a:OrganizationId>6400</a:OrganizationId>
                           <a:ParentId>1b6578f6-88eb-44b9-9663-c6788bb92692</a:ParentId>
                        </a:SenderDepartment>
                        <a:SenderOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxAddress>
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
                           <a:Inn>3655121717</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>342845795</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ООО Доверие</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ООО Доверие</a:Name>
                           <a:Ogrn>5188254672524</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6400</a:OrganizationId>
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
                        <a:SenderSimpleSignature>
                           <a:AttributesHash i:nil="true"/>
                           <a:DocumentHash i:nil="true"/>
                           <a:DocumentId i:nil="true"/>
                           <a:Id>00000000-0000-0000-0000-000000000000</a:Id>
                           <a:IsValid>false</a:IsValid>
                           <a:Raw i:nil="true"/>
                           <a:Requisites i:nil="true"/>
                           <a:SenderBoxId i:nil="true"/>
                           <a:SenderDepartmentId i:nil="true"/>
                           <a:SignatureMark>
                              <a:Code>0</a:Code>
                              <a:Description>Признак не указан</a:Description>
                              <a:Name>None</a:Name>
                           </a:SignatureMark>
                           <a:SignedAt>0001-01-01T00:00:00</a:SignedAt>
                           <a:ValidationCode i:nil="true"/>
                           <a:Version i:nil="true"/>
                        </a:SenderSimpleSignature>
                        <a:SenderStatus>SentSigned</a:SenderStatus>
                        <a:SignDate i:nil="true"/>
                     </a:DocumentFlow>
                  </a:Flows>
                  <a:FromDepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</a:FromDepartmentId>
                  <a:FromDepartmentName>Склад</a:FromDepartmentName>
                  <a:FromOrganizationName>ООО Доверие</a:FromOrganizationName>
                  <a:HasRelatedDocuments>false</a:HasRelatedDocuments>
                  <a:Id>8f00dbcc-4e4a-49a4-bf83-f81e308e3662</a:Id>
                  <a:MessageFrom>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:MessageFrom>
                  <a:MessageId>aae0ca5f-1709-4cbb-86d6-01068e374c83</a:MessageId>
                  <a:MultiStatus i:nil="true"/>
                  <a:Name>Гипотетический ТОРГ-13.jpg</a:Name>
                  <a:Nds i:nil="true"/>
                  <a:NeedReceipt>false</a:NeedReceipt>
                  <a:NeedSign>true</a:NeedSign>
                  <a:Number i:nil="true"/>
                  <a:Recipients/>
                  <a:RevocationStatus>NoRevocation</a:RevocationStatus>
                  <a:SentDate>2020-02-08T10:53:28.0815088</a:SentDate>
                  <a:Status i:type="a:UntypedDocumentFlowStatus">
                     <a:AdditionalStatus i:nil="true"/>
                     <a:DeliveryStatus>SentToRecipient</a:DeliveryStatus>
                     <a:SignStatus>WaitingForSign</a:SignStatus>
                  </a:Status>
                  <a:Sum i:nil="true"/>
                  <a:Tags/>
                  <a:UntypedKind i:nil="true"/>
               </a:DocumentEntryItem>
               <a:DocumentEntryItem>
                  <a:AvailableOperations>8394690</a:AvailableOperations>
                  <a:Comment i:nil="true"/>
                  <a:CustomField i:nil="true"/>
                  <a:Date>2020-02-07T13:23:27</a:Date>
                  <a:DocumentFlowParticipants>
                     <a:DocumentFlowParticipantShortInfo>
                        <a:BoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxId>
                        <a:DepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</a:DepartmentId>
                        <a:Roles/>
                     </a:DocumentFlowParticipantShortInfo>
                     <a:DocumentFlowParticipantShortInfo>
                        <a:BoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxId>
                        <a:DepartmentId>789a5e1c-0ea5-4573-bd1d-664e189a3cf1</a:DepartmentId>
                        <a:Roles/>
                     </a:DocumentFlowParticipantShortInfo>
                  </a:DocumentFlowParticipants>
                  <a:DocumentFlowStatusDescription i:nil="true"/>
                  <a:DocumentId>4af71182-a4d0-406d-b519-c4d239a2955b</a:DocumentId>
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
                  <a:FlowType>SentInternal</a:FlowType>
                  <a:Flows>
                     <a:DocumentFlow>
                        <a:Comment i:nil="true"/>
                        <a:FlowDate>2020-02-07T07:07:45.8165219</a:FlowDate>
                        <a:FlowType>SentInternal</a:FlowType>
                        <a:Id>dc15c7d4-33e1-436e-a889-b57af41d8d60</a:Id>
                        <a:ReceiveDate i:nil="true"/>
                        <a:RecipientDepartment>
                           <a:AdditionalInfo i:nil="true"/>
                           <a:Code>pvz0001</a:Code>
                           <a:Id>789a5e1c-0ea5-4573-bd1d-664e189a3cf1</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp i:nil="true"/>
                           <a:Name>ПВЗ №1</a:Name>
                           <a:OrganizationId>6400</a:OrganizationId>
                           <a:ParentId>1b6578f6-88eb-44b9-9663-c6788bb92692</a:ParentId>
                        </a:RecipientDepartment>
                        <a:RecipientOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxAddress>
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
                           <a:Inn>3655121717</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>342845795</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ООО Доверие</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ООО Доверие</a:Name>
                           <a:Ogrn>5188254672524</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6400</a:OrganizationId>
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
                           <a:AdditionalInfo i:nil="true"/>
                           <a:Code>sklad0001</a:Code>
                           <a:Id>d22da680-5f7c-49ea-9d48-02ffc7318664</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp i:nil="true"/>
                           <a:Name>Склад</a:Name>
                           <a:OrganizationId>6400</a:OrganizationId>
                           <a:ParentId>1b6578f6-88eb-44b9-9663-c6788bb92692</a:ParentId>
                        </a:SenderDepartment>
                        <a:SenderOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxAddress>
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
                           <a:Inn>3655121717</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>342845795</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ООО Доверие</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ООО Доверие</a:Name>
                           <a:Ogrn>5188254672524</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6400</a:OrganizationId>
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
                        <a:SenderSimpleSignature>
                           <a:AttributesHash i:nil="true"/>
                           <a:DocumentHash i:nil="true"/>
                           <a:DocumentId i:nil="true"/>
                           <a:Id>00000000-0000-0000-0000-000000000000</a:Id>
                           <a:IsValid>false</a:IsValid>
                           <a:Raw i:nil="true"/>
                           <a:Requisites i:nil="true"/>
                           <a:SenderBoxId i:nil="true"/>
                           <a:SenderDepartmentId i:nil="true"/>
                           <a:SignatureMark>
                              <a:Code>0</a:Code>
                              <a:Description>Признак не указан</a:Description>
                              <a:Name>None</a:Name>
                           </a:SignatureMark>
                           <a:SignedAt>0001-01-01T00:00:00</a:SignedAt>
                           <a:ValidationCode i:nil="true"/>
                           <a:Version i:nil="true"/>
                        </a:SenderSimpleSignature>
                        <a:SenderStatus>SentSigned</a:SenderStatus>
                        <a:SignDate i:nil="true"/>
                     </a:DocumentFlow>
                  </a:Flows>
                  <a:FromDepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</a:FromDepartmentId>
                  <a:FromDepartmentName>Склад</a:FromDepartmentName>
                  <a:FromOrganizationName>ООО Доверие</a:FromOrganizationName>
                  <a:HasRelatedDocuments>false</a:HasRelatedDocuments>
                  <a:Id>fb00757a-0cba-4f9b-93a1-a837930eed94</a:Id>
                  <a:MessageFrom>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:MessageFrom>
                  <a:MessageId>499c556f-3239-4a8e-a237-841f099f4a27</a:MessageId>
                  <a:MultiStatus i:nil="true"/>
                  <a:Name>DP_UVUTOCH_2TSc02e2d33-df42-40c4-9b43-c87794f88f60_2TSc02e2d33-df42-40c4-9b43-c87794f88f60_20200207_175a4016-03e1-4135-893a-9bfde711090b</a:Name>
                  <a:Nds i:nil="true"/>
                  <a:NeedReceipt>false</a:NeedReceipt>
                  <a:NeedSign>true</a:NeedSign>
                  <a:Number i:nil="true"/>
                  <a:Recipients/>
                  <a:RevocationStatus>NoRevocation</a:RevocationStatus>
                  <a:SentDate>2020-02-07T07:07:45.8165219</a:SentDate>
                  <a:Status i:type="a:UntypedDocumentFlowStatus">
                     <a:AdditionalStatus i:nil="true"/>
                     <a:DeliveryStatus>SentToRecipient</a:DeliveryStatus>
                     <a:SignStatus>WaitingForSign</a:SignStatus>
                  </a:Status>
                  <a:Sum i:nil="true"/>
                  <a:Tags/>
                  <a:UntypedKind i:nil="true"/>
               </a:DocumentEntryItem>
               <a:DocumentEntryItem>
                  <a:AvailableOperations>8394690</a:AvailableOperations>
                  <a:Comment i:nil="true"/>
                  <a:CustomField i:nil="true"/>
                  <a:Date>2020-02-06T13:23:27</a:Date>
                  <a:DocumentFlowParticipants>
                     <a:DocumentFlowParticipantShortInfo>
                        <a:BoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxId>
                        <a:DepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</a:DepartmentId>
                        <a:Roles/>
                     </a:DocumentFlowParticipantShortInfo>
                     <a:DocumentFlowParticipantShortInfo>
                        <a:BoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxId>
                        <a:DepartmentId>789a5e1c-0ea5-4573-bd1d-664e189a3cf1</a:DepartmentId>
                        <a:Roles/>
                     </a:DocumentFlowParticipantShortInfo>
                  </a:DocumentFlowParticipants>
                  <a:DocumentFlowStatusDescription i:nil="true"/>
                  <a:DocumentId>ab0f6d9a-0921-4674-b9f0-fa5f1649615e</a:DocumentId>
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
                  <a:FlowType>SentInternal</a:FlowType>
                  <a:Flows>
                     <a:DocumentFlow>
                        <a:Comment i:nil="true"/>
                        <a:FlowDate>2020-02-06T14:49:44.0494864</a:FlowDate>
                        <a:FlowType>SentInternal</a:FlowType>
                        <a:Id>599ba70c-2482-4413-a48f-e83c596e671f</a:Id>
                        <a:ReceiveDate>2020-02-07T06:06:09.9561316</a:ReceiveDate>
                        <a:RecipientDepartment>
                           <a:AdditionalInfo i:nil="true"/>
                           <a:Code>pvz0001</a:Code>
                           <a:Id>789a5e1c-0ea5-4573-bd1d-664e189a3cf1</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp i:nil="true"/>
                           <a:Name>ПВЗ №1</a:Name>
                           <a:OrganizationId>6400</a:OrganizationId>
                           <a:ParentId>1b6578f6-88eb-44b9-9663-c6788bb92692</a:ParentId>
                        </a:RecipientDepartment>
                        <a:RecipientOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxAddress>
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
                           <a:Inn>3655121717</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>342845795</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ООО Доверие</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ООО Доверие</a:Name>
                           <a:Ogrn>5188254672524</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6400</a:OrganizationId>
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
                        <a:RecipientSimpleSignature>
                           <a:AttributesHash i:nil="true"/>
                           <a:DocumentHash i:nil="true"/>
                           <a:DocumentId i:nil="true"/>
                           <a:Id>00000000-0000-0000-0000-000000000000</a:Id>
                           <a:IsValid>false</a:IsValid>
                           <a:Raw i:nil="true"/>
                           <a:Requisites i:nil="true"/>
                           <a:SenderBoxId i:nil="true"/>
                           <a:SenderDepartmentId i:nil="true"/>
                           <a:SignatureMark>
                              <a:Code>0</a:Code>
                              <a:Description>Признак не указан</a:Description>
                              <a:Name>None</a:Name>
                           </a:SignatureMark>
                           <a:SignedAt>0001-01-01T00:00:00</a:SignedAt>
                           <a:ValidationCode i:nil="true"/>
                           <a:Version i:nil="true"/>
                        </a:RecipientSimpleSignature>
                        <a:RecipientStatus>SignReceived</a:RecipientStatus>
                        <a:RecipientUser i:nil="true"/>
                        <a:RejectDate i:nil="true"/>
                        <a:SenderDepartment>
                           <a:AdditionalInfo i:nil="true"/>
                           <a:Code>sklad0001</a:Code>
                           <a:Id>d22da680-5f7c-49ea-9d48-02ffc7318664</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp i:nil="true"/>
                           <a:Name>Склад</a:Name>
                           <a:OrganizationId>6400</a:OrganizationId>
                           <a:ParentId>1b6578f6-88eb-44b9-9663-c6788bb92692</a:ParentId>
                        </a:SenderDepartment>
                        <a:SenderOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxAddress>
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
                           <a:Inn>3655121717</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>342845795</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ООО Доверие</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ООО Доверие</a:Name>
                           <a:Ogrn>5188254672524</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6400</a:OrganizationId>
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
                        <a:SenderSimpleSignature>
                           <a:AttributesHash i:nil="true"/>
                           <a:DocumentHash i:nil="true"/>
                           <a:DocumentId i:nil="true"/>
                           <a:Id>00000000-0000-0000-0000-000000000000</a:Id>
                           <a:IsValid>false</a:IsValid>
                           <a:Raw i:nil="true"/>
                           <a:Requisites i:nil="true"/>
                           <a:SenderBoxId i:nil="true"/>
                           <a:SenderDepartmentId i:nil="true"/>
                           <a:SignatureMark>
                              <a:Code>0</a:Code>
                              <a:Description>Признак не указан</a:Description>
                              <a:Name>None</a:Name>
                           </a:SignatureMark>
                           <a:SignedAt>0001-01-01T00:00:00</a:SignedAt>
                           <a:ValidationCode i:nil="true"/>
                           <a:Version i:nil="true"/>
                        </a:SenderSimpleSignature>
                        <a:SenderStatus>SentSigned</a:SenderStatus>
                        <a:SignDate>2020-02-07T06:06:10.3467154</a:SignDate>
                     </a:DocumentFlow>
                  </a:Flows>
                  <a:FromDepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</a:FromDepartmentId>
                  <a:FromDepartmentName>Склад</a:FromDepartmentName>
                  <a:FromOrganizationName>ООО Доверие</a:FromOrganizationName>
                  <a:HasRelatedDocuments>true</a:HasRelatedDocuments>
                  <a:Id>7d930d49-90ed-4207-845f-b5d607c9a5f9</a:Id>
                  <a:MessageFrom>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:MessageFrom>
                  <a:MessageId>6bf550a0-a813-4bb9-900e-9e8f7b07100d</a:MessageId>
                  <a:MultiStatus i:nil="true"/>
                  <a:Name>Гипотетический ТОРГ-13.jpeg</a:Name>
                  <a:Nds i:nil="true"/>
                  <a:NeedReceipt>false</a:NeedReceipt>
                  <a:NeedSign>true</a:NeedSign>
                  <a:Number i:nil="true"/>
                  <a:Recipients/>
                  <a:RevocationStatus>NoRevocation</a:RevocationStatus>
                  <a:SentDate>2020-02-06T14:49:44.0494864</a:SentDate>
                  <a:Status i:type="a:UntypedDocumentFlowStatus">
                     <a:AdditionalStatus i:nil="true"/>
                     <a:DeliveryStatus>DeliveredToRecipient</a:DeliveryStatus>
                     <a:SignStatus>Signed</a:SignStatus>
                  </a:Status>
                  <a:Sum i:nil="true"/>
                  <a:Tags/>
                  <a:UntypedKind i:nil="true"/>
               </a:DocumentEntryItem>
               <a:DocumentEntryItem>
                  <a:AvailableOperations>8394690</a:AvailableOperations>
                  <a:Comment i:nil="true"/>
                  <a:CustomField i:nil="true"/>
                  <a:Date>2020-02-06T13:23:27</a:Date>
                  <a:DocumentFlowParticipants>
                     <a:DocumentFlowParticipantShortInfo>
                        <a:BoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxId>
                        <a:DepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</a:DepartmentId>
                        <a:Roles/>
                     </a:DocumentFlowParticipantShortInfo>
                     <a:DocumentFlowParticipantShortInfo>
                        <a:BoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxId>
                        <a:DepartmentId>789a5e1c-0ea5-4573-bd1d-664e189a3cf1</a:DepartmentId>
                        <a:Roles/>
                     </a:DocumentFlowParticipantShortInfo>
                  </a:DocumentFlowParticipants>
                  <a:DocumentFlowStatusDescription i:nil="true"/>
                  <a:DocumentId>4a249c2d-abfa-4fa0-91a4-854d4c9e897e</a:DocumentId>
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
                  <a:FlowType>SentInternal</a:FlowType>
                  <a:Flows>
                     <a:DocumentFlow>
                        <a:Comment i:nil="true"/>
                        <a:FlowDate>2020-02-06T14:38:28.6093013</a:FlowDate>
                        <a:FlowType>SentInternal</a:FlowType>
                        <a:Id>4c33f4c0-cc90-4e18-8367-a4fa049846f8</a:Id>
                        <a:ReceiveDate>2020-02-06T14:38:44.8436234</a:ReceiveDate>
                        <a:RecipientDepartment>
                           <a:AdditionalInfo i:nil="true"/>
                           <a:Code>pvz0001</a:Code>
                           <a:Id>789a5e1c-0ea5-4573-bd1d-664e189a3cf1</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp i:nil="true"/>
                           <a:Name>ПВЗ №1</a:Name>
                           <a:OrganizationId>6400</a:OrganizationId>
                           <a:ParentId>1b6578f6-88eb-44b9-9663-c6788bb92692</a:ParentId>
                        </a:RecipientDepartment>
                        <a:RecipientOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxAddress>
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
                           <a:Inn>3655121717</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>342845795</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ООО Доверие</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ООО Доверие</a:Name>
                           <a:Ogrn>5188254672524</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6400</a:OrganizationId>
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
                        <a:RecipientStatus>NoSignNeeded</a:RecipientStatus>
                        <a:RecipientUser i:nil="true"/>
                        <a:RejectDate i:nil="true"/>
                        <a:SenderDepartment>
                           <a:AdditionalInfo i:nil="true"/>
                           <a:Code>sklad0001</a:Code>
                           <a:Id>d22da680-5f7c-49ea-9d48-02ffc7318664</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp i:nil="true"/>
                           <a:Name>Склад</a:Name>
                           <a:OrganizationId>6400</a:OrganizationId>
                           <a:ParentId>1b6578f6-88eb-44b9-9663-c6788bb92692</a:ParentId>
                        </a:SenderDepartment>
                        <a:SenderOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxAddress>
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
                           <a:Inn>3655121717</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>342845795</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ООО Доверие</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ООО Доверие</a:Name>
                           <a:Ogrn>5188254672524</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6400</a:OrganizationId>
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
                        <a:SenderSimpleSignature>
                           <a:AttributesHash i:nil="true"/>
                           <a:DocumentHash i:nil="true"/>
                           <a:DocumentId i:nil="true"/>
                           <a:Id>00000000-0000-0000-0000-000000000000</a:Id>
                           <a:IsValid>false</a:IsValid>
                           <a:Raw i:nil="true"/>
                           <a:Requisites i:nil="true"/>
                           <a:SenderBoxId i:nil="true"/>
                           <a:SenderDepartmentId i:nil="true"/>
                           <a:SignatureMark>
                              <a:Code>0</a:Code>
                              <a:Description>Признак не указан</a:Description>
                              <a:Name>None</a:Name>
                           </a:SignatureMark>
                           <a:SignedAt>0001-01-01T00:00:00</a:SignedAt>
                           <a:ValidationCode i:nil="true"/>
                           <a:Version i:nil="true"/>
                        </a:SenderSimpleSignature>
                        <a:SenderStatus>SentSigned</a:SenderStatus>
                        <a:SignDate i:nil="true"/>
                     </a:DocumentFlow>
                  </a:Flows>
                  <a:FromDepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</a:FromDepartmentId>
                  <a:FromDepartmentName>Склад</a:FromDepartmentName>
                  <a:FromOrganizationName>ООО Доверие</a:FromOrganizationName>
                  <a:HasRelatedDocuments>false</a:HasRelatedDocuments>
                  <a:Id>0ef52b82-e114-4a96-9376-ed5234731b7c</a:Id>
                  <a:MessageFrom>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:MessageFrom>
                  <a:MessageId>8d760eea-1083-4a5a-9cc7-39b651f514b3</a:MessageId>
                  <a:MultiStatus i:nil="true"/>
                  <a:Name>Гипотетический ТОРГ-13.jpeg</a:Name>
                  <a:Nds i:nil="true"/>
                  <a:NeedReceipt>false</a:NeedReceipt>
                  <a:NeedSign>false</a:NeedSign>
                  <a:Number i:nil="true"/>
                  <a:Recipients/>
                  <a:RevocationStatus>NoRevocation</a:RevocationStatus>
                  <a:SentDate>2020-02-06T14:38:28.6093013</a:SentDate>
                  <a:Status i:type="a:UntypedDocumentFlowStatus">
                     <a:AdditionalStatus i:nil="true"/>
                     <a:DeliveryStatus>DeliveredToRecipient</a:DeliveryStatus>
                     <a:SignStatus>NoSignNeeded</a:SignStatus>
                  </a:Status>
                  <a:Sum i:nil="true"/>
                  <a:Tags/>
                  <a:UntypedKind i:nil="true"/>
               </a:DocumentEntryItem>
               <a:DocumentEntryItem>
                  <a:AvailableOperations>8394690</a:AvailableOperations>
                  <a:Comment i:nil="true"/>
                  <a:CustomField i:nil="true"/>
                  <a:Date>2020-02-06T13:23:27</a:Date>
                  <a:DocumentFlowParticipants>
                     <a:DocumentFlowParticipantShortInfo>
                        <a:BoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxId>
                        <a:DepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</a:DepartmentId>
                        <a:Roles/>
                     </a:DocumentFlowParticipantShortInfo>
                     <a:DocumentFlowParticipantShortInfo>
                        <a:BoxId>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxId>
                        <a:DepartmentId>789a5e1c-0ea5-4573-bd1d-664e189a3cf1</a:DepartmentId>
                        <a:Roles/>
                     </a:DocumentFlowParticipantShortInfo>
                  </a:DocumentFlowParticipants>
                  <a:DocumentFlowStatusDescription i:nil="true"/>
                  <a:DocumentId>2dac2241-40d3-4433-8afa-39582fdaa60a</a:DocumentId>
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
                  <a:FlowType>SentInternal</a:FlowType>
                  <a:Flows>
                     <a:DocumentFlow>
                        <a:Comment i:nil="true"/>
                        <a:FlowDate>2020-02-06T14:32:32.9794955</a:FlowDate>
                        <a:FlowType>SentInternal</a:FlowType>
                        <a:Id>058e8541-feeb-4257-80d3-d959244c58ad</a:Id>
                        <a:ReceiveDate>2020-02-06T14:33:44.4398551</a:ReceiveDate>
                        <a:RecipientDepartment>
                           <a:AdditionalInfo i:nil="true"/>
                           <a:Code>pvz0001</a:Code>
                           <a:Id>789a5e1c-0ea5-4573-bd1d-664e189a3cf1</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp i:nil="true"/>
                           <a:Name>ПВЗ №1</a:Name>
                           <a:OrganizationId>6400</a:OrganizationId>
                           <a:ParentId>1b6578f6-88eb-44b9-9663-c6788bb92692</a:ParentId>
                        </a:RecipientDepartment>
                        <a:RecipientOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxAddress>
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
                           <a:Inn>3655121717</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>342845795</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ООО Доверие</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ООО Доверие</a:Name>
                           <a:Ogrn>5188254672524</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6400</a:OrganizationId>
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
                        <a:RecipientStatus>NoSignNeeded</a:RecipientStatus>
                        <a:RecipientUser i:nil="true"/>
                        <a:RejectDate i:nil="true"/>
                        <a:SenderDepartment>
                           <a:AdditionalInfo i:nil="true"/>
                           <a:Code>sklad0001</a:Code>
                           <a:Id>d22da680-5f7c-49ea-9d48-02ffc7318664</a:Id>
                           <a:IsDeleted>false</a:IsDeleted>
                           <a:Kpp i:nil="true"/>
                           <a:Name>Склад</a:Name>
                           <a:OrganizationId>6400</a:OrganizationId>
                           <a:ParentId>1b6578f6-88eb-44b9-9663-c6788bb92692</a:ParentId>
                        </a:SenderDepartment>
                        <a:SenderOrganization>
                           <a:Addresses/>
                           <a:Bank i:nil="true"/>
                           <a:Bik i:nil="true"/>
                           <a:BoxAddress>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:BoxAddress>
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
                           <a:Inn>3655121717</a:Inn>
                           <a:InvoiceReglamentAccepted>false</a:InvoiceReglamentAccepted>
                           <a:IsForeignCompany>false</a:IsForeignCompany>
                           <a:IsJuridical>true</a:IsJuridical>
                           <a:Kpp>342845795</a:Kpp>
                           <a:LastName i:nil="true"/>
                           <a:LegalAddress i:nil="true"/>
                           <a:LegalForm>ООО</a:LegalForm>
                           <a:LegalName>ООО Доверие</a:LegalName>
                           <a:MailingAddress i:nil="true"/>
                           <a:MiddleName i:nil="true"/>
                           <a:Name>ООО Доверие</a:Name>
                           <a:Ogrn>5188254672524</a:Ogrn>
                           <a:OperatorCode i:nil="true"/>
                           <a:OperatorServiceName i:nil="true"/>
                           <a:OrganizationId>6400</a:OrganizationId>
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
                        <a:SenderSimpleSignature>
                           <a:AttributesHash i:nil="true"/>
                           <a:DocumentHash i:nil="true"/>
                           <a:DocumentId i:nil="true"/>
                           <a:Id>00000000-0000-0000-0000-000000000000</a:Id>
                           <a:IsValid>false</a:IsValid>
                           <a:Raw i:nil="true"/>
                           <a:Requisites i:nil="true"/>
                           <a:SenderBoxId i:nil="true"/>
                           <a:SenderDepartmentId i:nil="true"/>
                           <a:SignatureMark>
                              <a:Code>0</a:Code>
                              <a:Description>Признак не указан</a:Description>
                              <a:Name>None</a:Name>
                           </a:SignatureMark>
                           <a:SignedAt>0001-01-01T00:00:00</a:SignedAt>
                           <a:ValidationCode i:nil="true"/>
                           <a:Version i:nil="true"/>
                        </a:SenderSimpleSignature>
                        <a:SenderStatus>SentSigned</a:SenderStatus>
                        <a:SignDate i:nil="true"/>
                     </a:DocumentFlow>
                  </a:Flows>
                  <a:FromDepartmentId>d22da680-5f7c-49ea-9d48-02ffc7318664</a:FromDepartmentId>
                  <a:FromDepartmentName>Склад</a:FromDepartmentName>
                  <a:FromOrganizationName>ООО Доверие</a:FromOrganizationName>
                  <a:HasRelatedDocuments>false</a:HasRelatedDocuments>
                  <a:Id>bac39394-47f6-49be-ac63-673ba2177838</a:Id>
                  <a:MessageFrom>c02e2d33df4240c49b43c87794f88f60@synerdocs.ru</a:MessageFrom>
                  <a:MessageId>23953ca9-8c83-48f6-a641-28a5cd48240a</a:MessageId>
                  <a:MultiStatus i:nil="true"/>
                  <a:Name>Гипотетический ТОРГ-13</a:Name>
                  <a:Nds i:nil="true"/>
                  <a:NeedReceipt>false</a:NeedReceipt>
                  <a:NeedSign>false</a:NeedSign>
                  <a:Number i:nil="true"/>
                  <a:Recipients/>
                  <a:RevocationStatus>NoRevocation</a:RevocationStatus>
                  <a:SentDate>2020-02-06T14:32:32.9794955</a:SentDate>
                  <a:Status i:type="a:UntypedDocumentFlowStatus">
                     <a:AdditionalStatus i:nil="true"/>
                     <a:DeliveryStatus>DeliveredToRecipient</a:DeliveryStatus>
                     <a:SignStatus>NoSignNeeded</a:SignStatus>
                  </a:Status>
                  <a:Sum i:nil="true"/>
                  <a:Tags/>
                  <a:UntypedKind i:nil="true"/>
               </a:DocumentEntryItem>
            </a:Items>
            <a:Total>5</a:Total>
         </GetInternalDocumentsResult>
      </GetInternalDocumentsResponse>
   </s:Body>
</s:Envelope>
```