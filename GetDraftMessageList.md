Запрос:
```xml
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel.Common">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GetDraftMessageList>
         <syn:authToken>5768828d-d134-4fb8-be1c-0e1da23ca7a7</syn:authToken>
         <syn:boxId>2cda705213c24cbf96c442e0bf56808e@synerdocs.ru</syn:boxId>
      </syn:GetDraftMessageList>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GetDraftMessageListResponse xmlns="http://synerdocs.ru">
         <GetDraftMessageListResult xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Items>
               <a:DraftMessage>
                  <a:BindDocuments>false</a:BindDocuments>
                  <a:CreateDate>2020-12-17T09:07:23.3417932</a:CreateDate>
                  <a:Documents>
                     <a:DraftDocument>
                        <a:Card i:nil="true"/>
                        <a:Comment i:nil="true"/>
                        <a:Content i:nil="true"/>
                        <a:ConversionSettings i:nil="true"/>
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
                        <a:FileName>123.bin</a:FileName>
                        <a:FileSize>78</a:FileSize>
                        <a:Id>0077f9a5-8aeb-454a-9939-ed8f9ad3226a</a:Id>
                        <a:Name>123.bin</a:Name>
                        <a:NeedReceipt>false</a:NeedReceipt>
                        <a:NeedSign>false</a:NeedSign>
                        <a:ParentDocumentId i:nil="true"/>
                        <a:SendOnlyToDocumentFlowParticipants i:nil="true"/>
                        <a:UntypedKind i:nil="true"/>
                        <a:ValidationStatus>
                           <a:Code>1</a:Code>
                           <a:Description>Успешно</a:Description>
                           <a:Name>Success</a:Name>
                        </a:ValidationStatus>
                     </a:DraftDocument>
                  </a:Documents>
                  <a:ForwardDocuments/>
                  <a:Id>a54f71ae-0b3e-4396-8d91-de5d33e9037a</a:Id>
                  <a:InternalRecipients/>
                  <a:Recipients/>
                  <a:RelatedDocuments/>
                  <a:SendMode>External</a:SendMode>
                  <a:SenderBoxId>2cda705213c24cbf96c442e0bf56808e@synerdocs.ru</a:SenderBoxId>
               </a:DraftMessage>
               <a:DraftMessage>
                  <a:BindDocuments>false</a:BindDocuments>
                  <a:CreateDate>2020-12-17T08:01:50.2906708</a:CreateDate>
                  <a:Documents>
                     <a:DraftDocument>
                        <a:Card i:nil="true"/>
                        <a:Comment i:nil="true"/>
                        <a:Content i:nil="true"/>
                        <a:ConversionSettings i:nil="true"/>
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
                        <a:FileName>123.bin</a:FileName>
                        <a:FileSize>78</a:FileSize>
                        <a:Id>c00557ef-fab6-4a98-8fed-557280e604e8</a:Id>
                        <a:Name>123.bin</a:Name>
                        <a:NeedReceipt>false</a:NeedReceipt>
                        <a:NeedSign>false</a:NeedSign>
                        <a:ParentDocumentId i:nil="true"/>
                        <a:SendOnlyToDocumentFlowParticipants i:nil="true"/>
                        <a:UntypedKind i:nil="true"/>
                        <a:ValidationStatus>
                           <a:Code>1</a:Code>
                           <a:Description>Успешно</a:Description>
                           <a:Name>Success</a:Name>
                        </a:ValidationStatus>
                     </a:DraftDocument>
                  </a:Documents>
                  <a:ForwardDocuments/>
                  <a:Id>c10bdc9f-dd79-4934-bf2f-4679b1c61100</a:Id>
                  <a:InternalRecipients/>
                  <a:Recipients/>
                  <a:RelatedDocuments/>
                  <a:SendMode>External</a:SendMode>
                  <a:SenderBoxId>2cda705213c24cbf96c442e0bf56808e@synerdocs.ru</a:SenderBoxId>
               </a:DraftMessage>
               <a:DraftMessage>
                  <a:BindDocuments>false</a:BindDocuments>
                  <a:CreateDate>2020-12-17T08:01:04.5592663</a:CreateDate>
                  <a:Documents>
                     <a:DraftDocument>
                        <a:Card i:nil="true"/>
                        <a:Comment i:nil="true"/>
                        <a:Content i:nil="true"/>
                        <a:ConversionSettings i:nil="true"/>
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
                        <a:FileName>123.bin</a:FileName>
                        <a:FileSize>78</a:FileSize>
                        <a:Id>578f5a4e-24e7-4579-9fac-4fb40da334f2</a:Id>
                        <a:Name>123.bin</a:Name>
                        <a:NeedReceipt>false</a:NeedReceipt>
                        <a:NeedSign>false</a:NeedSign>
                        <a:ParentDocumentId i:nil="true"/>
                        <a:SendOnlyToDocumentFlowParticipants i:nil="true"/>
                        <a:UntypedKind i:nil="true"/>
                        <a:ValidationStatus>
                           <a:Code>1</a:Code>
                           <a:Description>Успешно</a:Description>
                           <a:Name>Success</a:Name>
                        </a:ValidationStatus>
                     </a:DraftDocument>
                  </a:Documents>
                  <a:ForwardDocuments/>
                  <a:Id>578f5a4e-24e7-4579-9fac-4fb40da334f2</a:Id>
                  <a:InternalRecipients/>
                  <a:Recipients/>
                  <a:RelatedDocuments/>
                  <a:SendMode>External</a:SendMode>
                  <a:SenderBoxId>2cda705213c24cbf96c442e0bf56808e@synerdocs.ru</a:SenderBoxId>
               </a:DraftMessage>
               <a:DraftMessage>
                  <a:BindDocuments>true</a:BindDocuments>
                  <a:CreateDate>2020-12-15T11:12:04.312444</a:CreateDate>
                  <a:Documents>
                     <a:DraftDocument>
                        <a:Card i:nil="true"/>
                        <a:Comment/>
                        <a:Content i:nil="true"/>
                        <a:ConversionSettings i:nil="true"/>
                        <a:DocumentFlowParticipants i:nil="true"/>
                        <a:DocumentType>Untyped</a:DocumentType>
                        <a:DocumentTypeEnum>
                           <a:Code>27</a:Code>
                           <a:Description>Универсальный корректировочный документ</a:Description>
                           <a:Name>GeneralTransferCorrectionSeller</a:Name>
                        </a:DocumentTypeEnum>
                        <a:DocumentTypeInfo>
                           <a:DocumentType>
                              <a:Code>27</a:Code>
                              <a:Description>Универсальный корректировочный документ</a:Description>
                              <a:Name>GeneralTransferCorrectionSeller</a:Name>
                           </a:DocumentType>
                           <a:Purposes>
                              <a:EnumValue>
                                 <a:Code>2</a:Code>
                                 <a:Description>Корректировка</a:Description>
                                 <a:Name>Correction</a:Name>
                              </a:EnumValue>
                              <a:EnumValue>
                                 <a:Code>11</a:Code>
                                 <a:Description>Счет-фактура</a:Description>
                                 <a:Name>Invoice</a:Name>
                              </a:EnumValue>
                              <a:EnumValue>
                                 <a:Code>12</a:Code>
                                 <a:Description>Передача</a:Description>
                                 <a:Name>Transfer</a:Name>
                              </a:EnumValue>
                           </a:Purposes>
                           <a:UntypedKind i:nil="true"/>
                           <a:VersionNumber>2</a:VersionNumber>
                        </a:DocumentTypeInfo>
                        <a:FileName>ON_KORSCHFDOPPR_2AL-9B379523-5147-4ACB-98CC-8FA895D1F891-00000_2IGe4e6c7c3-134c-478c-abc3-a2342f5bfec2_20201215_3d50c1bf-1227-4092-99b1-a7eb9c3e248f.xml</a:FileName>
                        <a:FileSize>6409</a:FileSize>
                        <a:Id>7178d4b9-6329-4fb3-b729-d62fff1991cd</a:Id>
                        <a:Name>Корректировочный счет-фактура и документ об изменении стоимости отгруженных товаров (выполненных работ, оказанных услуг), переданных имущественных прав № KF0004923 от 11.12.2020 г.</a:Name>
                        <a:NeedReceipt>false</a:NeedReceipt>
                        <a:NeedSign>true</a:NeedSign>
                        <a:ParentDocumentId i:nil="true"/>
                        <a:SendOnlyToDocumentFlowParticipants>false</a:SendOnlyToDocumentFlowParticipants>
                        <a:UntypedKind i:nil="true"/>
                        <a:ValidationStatus>
                           <a:Code>3</a:Code>
                           <a:Description>Предупреждение</a:Description>
                           <a:Name>Warning</a:Name>
                        </a:ValidationStatus>
                     </a:DraftDocument>
                  </a:Documents>
                  <a:ForwardDocuments/>
                  <a:Id>409e85a8-d27a-4d2c-ba21-f6e46c40f38b</a:Id>
                  <a:InternalRecipients>
                     <a:InternalMessageRecipient>
                        <a:DepartmentId>d060a062-12ee-46d5-b7e2-8defd1c12892</a:DepartmentId>
                        <a:DepartmentName>Головное подразделение</a:DepartmentName>
                        <a:UserLogin i:nil="true"/>
                     </a:InternalMessageRecipient>
                  </a:InternalRecipients>
                  <a:Recipients/>
                  <a:RelatedDocuments>
                     <a:DraftMessageRelation>
                        <a:DocumentId>b44d7fbf-4a11-4702-8814-2b8ff49ef4ed</a:DocumentId>
                     </a:DraftMessageRelation>
                  </a:RelatedDocuments>
                  <a:SendMode>External</a:SendMode>
                  <a:SenderBoxId>2cda705213c24cbf96c442e0bf56808e@synerdocs.ru</a:SenderBoxId>
               </a:DraftMessage>
               <a:DraftMessage>
                  <a:BindDocuments>false</a:BindDocuments>
                  <a:CreateDate>2020-12-09T08:27:42.2527855</a:CreateDate>
                  <a:Documents>
                     <a:DraftDocument>
                        <a:Card i:nil="true"/>
                        <a:Comment/>
                        <a:Content i:nil="true"/>
                        <a:ConversionSettings i:nil="true"/>
                        <a:DocumentFlowParticipants i:nil="true"/>
                        <a:DocumentType>Untyped</a:DocumentType>
                        <a:DocumentTypeEnum>
                           <a:Code>30</a:Code>
                           <a:Description>Транспортная накладная (титул грузоотправителя)</a:Description>
                           <a:Name>TransportWaybillConsignorTitle</a:Name>
                        </a:DocumentTypeEnum>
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
                        <a:FileName>TN_GRUZOTPR_20201209_5f5e15ce-8ce5-4693-b994-61e01ed785d8.xml</a:FileName>
                        <a:FileSize>1096</a:FileSize>
                        <a:Id>1cc7d2ac-f026-46c6-8d2d-0373076e9bf6</a:Id>
                        <a:Name>Транспортная накладная от 09.12.2020 г.</a:Name>
                        <a:NeedReceipt>false</a:NeedReceipt>
                        <a:NeedSign>false</a:NeedSign>
                        <a:ParentDocumentId i:nil="true"/>
                        <a:SendOnlyToDocumentFlowParticipants>false</a:SendOnlyToDocumentFlowParticipants>
                        <a:UntypedKind i:nil="true"/>
                        <a:ValidationStatus>
                           <a:Code>1</a:Code>
                           <a:Description>Успешно</a:Description>
                           <a:Name>Success</a:Name>
                        </a:ValidationStatus>
                     </a:DraftDocument>
                     <a:DraftDocument>
                        <a:Card i:nil="true"/>
                        <a:Comment/>
                        <a:Content i:nil="true"/>
                        <a:ConversionSettings i:nil="true"/>
                        <a:DocumentFlowParticipants i:nil="true"/>
                        <a:DocumentType>Untyped</a:DocumentType>
                        <a:DocumentTypeEnum>
                           <a:Code>30</a:Code>
                           <a:Description>Транспортная накладная (титул грузоотправителя)</a:Description>
                           <a:Name>TransportWaybillConsignorTitle</a:Name>
                        </a:DocumentTypeEnum>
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
                        <a:FileName>TN_GRUZOTPR_20201209_cae8b5aa-2302-48cb-9500-24952012f68e.xml</a:FileName>
                        <a:FileSize>1128</a:FileSize>
                        <a:Id>face1b71-1fc3-4ebb-b03b-1c9cf1beeb03</a:Id>
                        <a:Name>Транспортная накладная от 09.12.2020 г.</a:Name>
                        <a:NeedReceipt>false</a:NeedReceipt>
                        <a:NeedSign>false</a:NeedSign>
                        <a:ParentDocumentId i:nil="true"/>
                        <a:SendOnlyToDocumentFlowParticipants>false</a:SendOnlyToDocumentFlowParticipants>
                        <a:UntypedKind i:nil="true"/>
                        <a:ValidationStatus>
                           <a:Code>1</a:Code>
                           <a:Description>Успешно</a:Description>
                           <a:Name>Success</a:Name>
                        </a:ValidationStatus>
                     </a:DraftDocument>
                  </a:Documents>
                  <a:ForwardDocuments/>
                  <a:Id>a2b78f90-ecbb-41dd-bab3-ba84184dd658</a:Id>
                  <a:InternalRecipients>
                     <a:InternalMessageRecipient>
                        <a:DepartmentId>d060a062-12ee-46d5-b7e2-8defd1c12892</a:DepartmentId>
                        <a:DepartmentName>Головное подразделение</a:DepartmentName>
                        <a:UserLogin i:nil="true"/>
                     </a:InternalMessageRecipient>
                  </a:InternalRecipients>
                  <a:Recipients/>
                  <a:RelatedDocuments/>
                  <a:SendMode>External</a:SendMode>
                  <a:SenderBoxId>2cda705213c24cbf96c442e0bf56808e@synerdocs.ru</a:SenderBoxId>
               </a:DraftMessage>
               <a:DraftMessage>
                  <a:BindDocuments>false</a:BindDocuments>
                  <a:CreateDate>2020-12-09T06:31:40.4290986</a:CreateDate>
                  <a:Documents>
                     <a:DraftDocument>
                        <a:Card i:nil="true"/>
                        <a:Comment/>
                        <a:Content i:nil="true"/>
                        <a:ConversionSettings i:nil="true"/>
                        <a:DocumentFlowParticipants i:nil="true"/>
                        <a:DocumentType>Untyped</a:DocumentType>
                        <a:DocumentTypeEnum>
                           <a:Code>30</a:Code>
                           <a:Description>Транспортная накладная (титул грузоотправителя)</a:Description>
                           <a:Name>TransportWaybillConsignorTitle</a:Name>
                        </a:DocumentTypeEnum>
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
                        <a:FileName>TN_GRUZOTPR_20201209_2f1973d8-86fe-4326-bf8c-09fb05776ba7.xml</a:FileName>
                        <a:FileSize>2304</a:FileSize>
                        <a:Id>de69f6ca-8c82-4e79-a41c-086817b15303</a:Id>
                        <a:Name>Транспортная накладная № 24 от 28.11.2020 г.</a:Name>
                        <a:NeedReceipt>false</a:NeedReceipt>
                        <a:NeedSign>false</a:NeedSign>
                        <a:ParentDocumentId i:nil="true"/>
                        <a:SendOnlyToDocumentFlowParticipants>false</a:SendOnlyToDocumentFlowParticipants>
                        <a:UntypedKind i:nil="true"/>
                        <a:ValidationStatus>
                           <a:Code>1</a:Code>
                           <a:Description>Успешно</a:Description>
                           <a:Name>Success</a:Name>
                        </a:ValidationStatus>
                     </a:DraftDocument>
                  </a:Documents>
                  <a:ForwardDocuments/>
                  <a:Id>c4af56b0-d226-428b-a61f-f2fe650d3ee1</a:Id>
                  <a:InternalRecipients>
                     <a:InternalMessageRecipient>
                        <a:DepartmentId>d060a062-12ee-46d5-b7e2-8defd1c12892</a:DepartmentId>
                        <a:DepartmentName>Головное подразделение</a:DepartmentName>
                        <a:UserLogin i:nil="true"/>
                     </a:InternalMessageRecipient>
                  </a:InternalRecipients>
                  <a:Recipients/>
                  <a:RelatedDocuments/>
                  <a:SendMode>External</a:SendMode>
                  <a:SenderBoxId>2cda705213c24cbf96c442e0bf56808e@synerdocs.ru</a:SenderBoxId>
               </a:DraftMessage>
            </a:Items>
            <a:TotalCount>6</a:TotalCount>
         </GetDraftMessageListResult>
      </GetDraftMessageListResponse>
   </s:Body>
</s:Envelope>
``` 