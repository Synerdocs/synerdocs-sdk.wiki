Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetFlowDocumentInfo>        
         <syn:authToken>ebc25c3f-5f46-47b6-970c-6009c084f605</syn:authToken>        
         <syn:boxId>38a0aa4d84364d088ac334f87623e242@synerdocs.ru</syn:boxId>
         <syn:documentId>ff605dbb-1054-4592-8fb0-839ae3b38ec1</syn:documentId>        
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
            <a:AvailableOperations>227212</a:AvailableOperations>
            <a:Comment i:nil="true"/>
            <a:CountRelatedDocuments>0</a:CountRelatedDocuments>
            <a:Document>
               <a:Card i:nil="true"/>
               <a:Comment i:nil="true"/>
               <a:Content i:nil="true"/>
               <a:CustomField i:nil="true"/>
               <a:Date i:nil="true"/>
               <a:DocumentFlowParticipants i:nil="true"/>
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
               <a:FileName>Unsigned.txt</a:FileName>
               <a:FileSize>3</a:FileSize>
               <a:FromBoxId i:nil="true"/>
               <a:Id>ff605dbb-1054-4592-8fb0-839ae3b38ec1</a:Id>
               <a:IsDeleted>false</a:IsDeleted>
               <a:IsLegitimate>true</a:IsLegitimate>
               <a:Name>Unsigned</a:Name>
               <a:NeedReceipt>false</a:NeedReceipt>
               <a:NeedSign>true</a:NeedSign>
               <a:NonLegitimateReasons/>
               <a:NoticeRequired>true</a:NoticeRequired>
               <a:Number i:nil="true"/>
               <a:ParentDocumentId i:nil="true"/>
               <a:RelatedDocumentIds i:nil="true" xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays"/>
               <a:RootDocumentId i:nil="true"/>
               <a:SendOnlyToDocumentFlowParticipants i:nil="true"/>
               <a:SentDate>2019-07-25T07:26:37.3699289</a:SentDate>
               <a:SourceDocumentId i:nil="true"/>
               <a:Sum i:nil="true"/>
               <a:UntypedKind i:nil="true"/>
            </a:Document>
            <a:DocumentFlowStatusDescription>
               <a:AdditionalStatus>Документ был подготовлен вами</a:AdditionalStatus>
               <a:AdditionalStatuses xmlns:b="http://schemas.microsoft.com/2003/10/Serialization/Arrays">
                  <b:string>Документ был подготовлен вами</b:string>
               </a:AdditionalStatuses>
               <a:Status>Требуется подпись</a:Status>
            </a:DocumentFlowStatusDescription>
            <a:DocumentTags/>
            <a:From>2280698779674c218a25654ae9588595@synerdocs.ru</a:From>
            <a:FromDepartmentId>b259656a-6c16-4773-af26-fb5f16f470d0</a:FromDepartmentId>
            <a:FromDepartmentName>Головное подразделение</a:FromDepartmentName>
            <a:FromOrganizationtName>ПАО "Лапа"</a:FromOrganizationtName>
            <a:MessageId>57b92002-6fab-49a4-9740-5ee3160dc1c2</a:MessageId>
            <a:MultiStatus i:nil="true"/>
            <a:Recipients>
               <a:MessageRecipientWithStatus>
                  <a:DepartmentId>188e4486-85b4-4d38-a495-a64a4f0667dd</a:DepartmentId>
                  <a:DepartmentName>Головное подразделение</a:DepartmentName>
                  <a:OrganizationBoxId>38a0aa4d84364d088ac334f87623e242@synerdocs.ru</a:OrganizationBoxId>
                  <a:OrganizationName>ООО МКК "А-ПЛАН"</a:OrganizationName>
                  <a:Status i:type="a:UntypedDocumentFlowStatus">
                     <a:AdditionalStatus>Подготовлено вами</a:AdditionalStatus>
                     <a:DeliveryStatus>SentToRecipient</a:DeliveryStatus>
                     <a:SignStatus>WaitingForSign</a:SignStatus>
                  </a:Status>
               </a:MessageRecipientWithStatus>
            </a:Recipients>
            <a:RelatedDocuments i:nil="true"/>
            <a:RevocationOffers/>
            <a:RevocationStatus>NoRevocation</a:RevocationStatus>
            <a:SentDate>2019-07-25T07:26:37.3699289</a:SentDate>
            <a:ServiceDocuments i:nil="true"/>
            <a:ServiceDocumentsWithSimpleSignatures/>
            <a:Signs i:nil="true"/>
            <a:SimpleSignatures/>
            <a:Status i:type="a:UntypedDocumentFlowStatus">
               <a:AdditionalStatus>Подготовлено вами</a:AdditionalStatus>
               <a:DeliveryStatus>SentToRecipient</a:DeliveryStatus>
               <a:SignStatus>WaitingForSign</a:SignStatus>
            </a:Status>
            <a:Tags/>
            <a:To>38a0aa4d84364d088ac334f87623e242@synerdocs.ru</a:To>
            <a:ToDepartmentId>188e4486-85b4-4d38-a495-a64a4f0667dd</a:ToDepartmentId>
            <a:Entries i:nil="true"/>
            <a:FlowType>SentSigned</a:FlowType>
            <a:Flows i:nil="true"/>
         </GetFlowDocumentInfoResult>
      </GetFlowDocumentInfoResponse>
   </s:Body>
</s:Envelope>
```