Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetFlowDocumentInfo>         
         <syn:authToken>4a6595ad-6300-43ca-9bd5-5bc9d65e679c</syn:authToken>         
         <syn:boxId>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</syn:boxId> 
         <!--ИД документа. для которого запрашивается информация-->
         <syn:documentId>8951e24f-48c3-4751-9da7-f2b7dbc2fb4d</syn:documentId>         
         <syn:requestParams/>
      </syn:GetFlowDocumentInfo>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetFlowDocumentInfoResponse xmlns="http://synerdocs.ru">
         <GetFlowDocumentInfoResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:AvailableOperations>13636552</a:AvailableOperations>
            <a:Comment i:nil="true"/>
            <a:CountRelatedDocuments>0</a:CountRelatedDocuments>
            <a:Document>
               <a:Card i:nil="true"/>
               <a:Comment i:nil="true"/>
               <a:Content i:nil="true"/>
               <a:CustomField i:nil="true"/>
               <a:Date i:nil="true"/>
               <!--Список участников документооборота и их ролей-->
               <a:DocumentFlowParticipants>
                  <a:DocumentFlowParticipantShortInfo>
                     <a:BoxId>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</a:BoxId>
                     <a:DepartmentId>41bc4678-2b22-4c0c-be74-4db86bf6ecaa</a:DepartmentId>
                     <a:Roles>
                        <a:EnumValue>
                           <a:Code>1</a:Code>
                           <a:Description>Грузоотправитель</a:Description>
                           <a:Name>Consignor</a:Name>
                        </a:EnumValue>
                     </a:Roles>
                  </a:DocumentFlowParticipantShortInfo>
                  <a:DocumentFlowParticipantShortInfo>
                     <a:BoxId>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</a:BoxId>
                     <a:DepartmentId>8df54cec-595f-46ce-bb83-1f873a7b960f</a:DepartmentId>
                     <a:Roles>
                        <a:EnumValue>
                           <a:Code>2</a:Code>
                           <a:Description>Грузополучатель</a:Description>
                           <a:Name>Consignee</a:Name>
                        </a:EnumValue>
                     </a:Roles>
                  </a:DocumentFlowParticipantShortInfo>
                  <a:DocumentFlowParticipantShortInfo>
                     <a:BoxId>46b49fc62b224710a34845a8c1d3afcf@synerdocs.ru</a:BoxId>
                     <a:DepartmentId>db41cc67-6a4d-4fbd-84b0-d3285b3232d0</a:DepartmentId>
                     <a:Roles>
                        <a:EnumValue>
                           <a:Code>4</a:Code>
                           <a:Description>Перевозчик</a:Description>
                           <a:Name>Carrier</a:Name>
                        </a:EnumValue>
                     </a:Roles>
                  </a:DocumentFlowParticipantShortInfo>
                  <a:DocumentFlowParticipantShortInfo>
                     <a:BoxId>46b49fc62b224710a34845a8c1d3afcf@synerdocs.ru</a:BoxId>
                     <a:DepartmentId>0247e372-8a78-4e76-9aa0-e7f38e4a5a0f</a:DepartmentId>
                     <a:Roles>
                        <a:EnumValue>
                           <a:Code>3</a:Code>
                           <a:Description>Водитель</a:Description>
                           <a:Name>Driver</a:Name>
                        </a:EnumValue>
                     </a:Roles>
                  </a:DocumentFlowParticipantShortInfo>
               </a:DocumentFlowParticipants>
               <a:DocumentType>Untyped</a:DocumentType>
               <a:DocumentTypeEnum>
                  <a:Code>30</a:Code>
                  <a:Description>Транспортная накладная (титул грузоотправителя)</a:Description>
                  <a:Name>TransportWaybillConsignorTitle</a:Name>
               </a:DocumentTypeEnum>
               <!--Тип документа-->
               <a:DocumentTypeInfo>
                  <a:DocumentType>
                     <a:Code>30</a:Code>
                     <a:Description>Транспортная накладная (титул грузоотправителя)</a:Description>
                     <a:Name>TransportWaybillConsignorTitle</a:Name>
                  </a:DocumentType>
                  <a:Purposes/>
                  <a:UntypedKind i:nil="true"/>
                  <a:VersionNumber>1</a:VersionNumber>
               </a:DocumentTypeInfo>
               <a:FileName>TN_GRUZOTPR_20200113_3d0fd047-48f8-487a-a58c-a09f66d8f2f8.xml</a:FileName>
               <a:FileSize>4432</a:FileSize>
               <a:FromBoxId i:nil="true"/>
               <a:Id>8951e24f-48c3-4751-9da7-f2b7dbc2fb4d</a:Id>
               <a:IsDeleted>false</a:IsDeleted>
               <a:IsLegitimate>true</a:IsLegitimate>
               <a:Name>Транспортная накладная № 586 от 14.12.2019 г.</a:Name>
               <a:NeedReceipt>false</a:NeedReceipt>
               <a:NeedSign>true</a:NeedSign>
               <a:NonLegitimateReasons/>
               <a:NoticeRequired>false</a:NoticeRequired>
               <a:Number i:nil="true"/>
               <a:ParentDocumentId i:nil="true"/>
               <a:RelatedDocumentIds i:nil="true" xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays"/>
               <a:RootDocumentId i:nil="true"/>
               <a:SendOnlyToDocumentFlowParticipants i:nil="true"/>
               <a:SentDate>2020-01-14T11:25:45.3548513</a:SentDate>
               <a:SourceDocumentId i:nil="true"/>
               <a:Sum i:nil="true"/>
               <a:UntypedKind i:nil="true"/>
            </a:Document>
            <a:DocumentFlowStatusDescription>
            	
               <a:AdditionalStatus>Получен груз для доставки</a:AdditionalStatus>
               <!--Список дополнительных статусов документа-->
               <a:AdditionalStatuses xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
                  <b:string>Получен груз для доставки</b:string>
               </a:AdditionalStatuses>
               <!--Статус документа для текущего участника-->
               <a:Status>Требуется подтвердить получение груза</a:Status>
            </a:DocumentFlowStatusDescription>
            <a:DocumentTags>
               <a:DocumentTag>
                  <a:Comment i:nil="true"/>
                  <a:CreateDate>2020-01-14T11:31:38.0979965</a:CreateDate>
                  <a:DocumentId>8951e24f-48c3-4751-9da7-f2b7dbc2fb4d</a:DocumentId>
                  <a:Id>186e3c57-639f-4e7b-ae5c-7b00906e8b03</a:Id>
                  <a:Login>89508328198</a:Login>
                  <a:OrganizationBoxId>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</a:OrganizationBoxId>
                  <a:TagType>UserDefined</a:TagType>
                  <a:TagTypeEnum>
                     <a:Code>7</a:Code>
                     <a:Description>Получен груз для доставки</a:Description>
                     <a:Name>CargoReceived</a:Name>
                  </a:TagTypeEnum>
                  <a:User>
                     <a:FirstName>Анатолий</a:FirstName>
                     <a:LastName>Пухов</a:LastName>
                     <a:Login>89508328198</a:Login>
                     <a:MiddleName>Сергеевич</a:MiddleName>
                     <a:Position i:nil="true"/>
                  </a:User>
               </a:DocumentTag>
            </a:DocumentTags>
            <a:From>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</a:From>
            <a:FromDepartmentId>41bc4678-2b22-4c0c-be74-4db86bf6ecaa</a:FromDepartmentId>
            <a:FromDepartmentName>Территория Южная часть промзоны Горелово</a:FromDepartmentName>
            <a:FromOrganizationtName>ООО "ПИТ-ПРОДУКТ"</a:FromOrganizationtName>
            <a:MessageId>2809c207-6dd0-4107-a7b9-38d46a6620ac</a:MessageId>
            <a:MultiStatus>
               <a:DeliveredCount>0</a:DeliveredCount>
               <a:MultiDeliveryStatus>SentToRecipients</a:MultiDeliveryStatus>
               <a:MultiSignStatus>WaitingForSign</a:MultiSignStatus>
               <a:RecipientsCount>3</a:RecipientsCount>
               <a:SignedCount>0</a:SignedCount>
            </a:MultiStatus>
            <a:Recipients>
               <a:MessageRecipientWithStatus>
                  <a:DepartmentId>8df54cec-595f-46ce-bb83-1f873a7b960f</a:DepartmentId>
                  <a:DepartmentName>Елино д</a:DepartmentName>
                  <a:OrganizationBoxId>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</a:OrganizationBoxId>
                  <a:OrganizationName>ООО "ПИТ-ПРОДУКТ"</a:OrganizationName>
                  <a:Status i:type="a:UntypedDocumentFlowStatus">
                     <a:AdditionalStatus>Получен груз для доставки</a:AdditionalStatus>
                     <a:DeliveryStatus>SentToRecipient</a:DeliveryStatus>
                     <a:SignStatus>WaitingForSign</a:SignStatus>
                  </a:Status>
               </a:MessageRecipientWithStatus>
               <a:MessageRecipientWithStatus>
                  <a:DepartmentId>db41cc67-6a4d-4fbd-84b0-d3285b3232d0</a:DepartmentId>
                  <a:DepartmentName>Головное подразделение</a:DepartmentName>
                  <a:OrganizationBoxId>46b49fc62b224710a34845a8c1d3afcf@synerdocs.ru</a:OrganizationBoxId>
                  <a:OrganizationName>ООО "ЛТЛ КОМПАНИ"</a:OrganizationName>
                  <a:Status i:type="a:UntypedDocumentFlowStatus">
                     <a:AdditionalStatus>Получен груз для доставки</a:AdditionalStatus>
                     <a:DeliveryStatus>SentToRecipient</a:DeliveryStatus>
                     <a:SignStatus>WaitingForSign</a:SignStatus>
                  </a:Status>
               </a:MessageRecipientWithStatus>
               <a:MessageRecipientWithStatus>
                  <a:DepartmentId>0247e372-8a78-4e76-9aa0-e7f38e4a5a0f</a:DepartmentId>
                  <a:DepartmentName>Пухов Анатолий Сергеевич</a:DepartmentName>
                  <a:OrganizationBoxId>46b49fc62b224710a34845a8c1d3afcf@synerdocs.ru</a:OrganizationBoxId>
                  <a:OrganizationName>ООО "ЛТЛ КОМПАНИ"</a:OrganizationName>
                  <a:Status i:type="a:UntypedDocumentFlowStatus">
                     <a:AdditionalStatus>Получен груз для доставки</a:AdditionalStatus>
                     <a:DeliveryStatus>SentToRecipient</a:DeliveryStatus>
                     <a:SignStatus>WaitingForSign</a:SignStatus>
                  </a:Status>
               </a:MessageRecipientWithStatus>
            </a:Recipients>
            <a:RelatedDocuments i:nil="true"/>
            <a:RevocationOffers/>
            <a:RevocationStatus>NoRevocation</a:RevocationStatus>
            <a:SentDate>2020-01-14T11:25:45.3548513</a:SentDate>
            <a:ServiceDocuments i:nil="true"/>
            <a:ServiceDocumentsWithSimpleSignatures/>
            <a:Signs i:nil="true"/>
            <a:SimpleSignatures/>
            <a:Status i:type="a:UntypedDocumentFlowStatus">
               <a:AdditionalStatus>Получен груз для доставки</a:AdditionalStatus>
               <a:DeliveryStatus>SentToRecipient</a:DeliveryStatus>
               <a:SignStatus>WaitingForSign</a:SignStatus>
            </a:Status>
            <a:Tags/>
            <a:To>5beb54ad5a4543aeadcfa8857f3857d8@synerdocs.ru</a:To>
            <a:ToDepartmentId>8df54cec-595f-46ce-bb83-1f873a7b960f</a:ToDepartmentId>
            <a:Entries i:nil="true"/>
            <a:FlowType>SentSigned</a:FlowType>
            <a:Flows i:nil="true"/>
         </GetFlowDocumentInfoResult>
      </GetFlowDocumentInfoResponse>
   </s:Body>
</s:Envelope>
```