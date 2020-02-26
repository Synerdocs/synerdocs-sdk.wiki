Запрос:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:syn="http://synerdocs.ru" xmlns:mid="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:arr="http://schemas.microsoft.com/2003/10/Serialization/Arrays" xmlns:mid1="http://schemas.datacontract.org/2004/07/Midway.ObjectModel.Common">
   <soapenv:Header/>
   <soapenv:Body>
      <syn:GenerateGeneralTransferSellerV2>
         <syn:credentials>
            <mid:AuthToken>d9665375-9c2e-4a23-85cd-dbc4a74bf303</mid:AuthToken>
         </syn:credentials>
         <syn:request>
            <mid:Model>
               <mid:Buyers>
                  <mid:Contragent>
                     <mid:Inn>1123291976</mid:Inn>
                     <mid:Kpp>182244157</mid:Kpp>
                     <mid:OrganizationName>Публичное Акционерное Общество "Ботинок"</mid:OrganizationName>           
                     <mid:Address>                     
                        <!--Указываем тип адреса - Адрес в РФ-->
                        <mid:AddressLocationType>
                           <mid:Code>0</mid:Code>						
                        </mid:AddressLocationType>
                        <mid:PostalCode>630001</mid:PostalCode>
                        <!--При указании адреса код региона - обязательно к заполнению-->
                        <mid:RegionCode>54</mid:RegionCode>                        
                        <mid:Street>Красный проспект</mid:Street>
                     </mid:Address>                     
                     <mid:OrganizationType>                     
                        <!--Тип организации, 1- ЮЛ -->
                        <mid:Code>1</mid:Code>                        
                     </mid:OrganizationType>
                  </mid:Contragent>
               </mid:Buyers>
			<!--Заполнение ГО и ГП, если есть необходимость -->
			<mid:Consignees/>        		
         	     <mid:Consignors/>        		
               <mid:CreatedDate>2020-02-25T10:46:47</mid:CreatedDate>
               <!--Валюта в документе - обязательное поле-->
               <mid:Currency>               
                  <mid:Currency>            
                     <mid:Code>643</mid:Code>					 
                  </mid:Currency>
               </mid:Currency>
               <!--Составитель документа - обязательное поле-->
               <mid:Drafter>
                  <mid:OrganizationName>ПАО "Коньки"</mid:OrganizationName>                            
               </mid:Drafter>
               <!--Функция УПД. 1 - СЧФДОП-->
               <mid:ExecutedFunction>
                  <mid:Code>1</mid:Code>				  
               </mid:ExecutedFunction>            
               <mid:GeneralTransferArea>
                  <mid:Items>
                     <mid:GeneralTransferItemV2>
                        <mid:GrossAmount>1200</mid:GrossAmount>
                        <mid:NetAmount>1000</mid:NetAmount>
                        <mid:Price>100</mid:Price>
                        <mid:Quantity>10</mid:Quantity>
                        <mid:UnitOfMeasure>
                           <mid:Code>796</mid:Code>
                        </mid:UnitOfMeasure>
                        <mid:VatAmount>
                           <mid:Amount>200</mid:Amount>
                           <mid:VatAmountType>
                              <mid:Code>1</mid:Code>
                           </mid:VatAmountType>
                        </mid:VatAmount>
                        <!--Налоговая ставка 3 - 20%-->
                        <mid:VatRate>
                           <mid:Code>3</mid:Code>                           
                        </mid:VatRate>
                        <mid:Name>Услуги по перевозке груза из Республика Мордовия, г Рузаевка, ул Заводская 1-я в Самарская область, г Похвистнево, ул Кооперативная, заказ №27701</mid:Name>
                        <mid:Number>1</mid:Number>
                     </mid:GeneralTransferItemV2>
                  </mid:Items>
                  <mid:Total>
                     <!--Всего по документу-->
                     <mid:GrossAmount>1200</mid:GrossAmount>
                     <mid:NetAmount>1000</mid:NetAmount>
                      <mid:VatAmount>
                        <mid:Amount>200</mid:Amount>
                        <mid:VatAmountType>
                           <mid:Code>1</mid:Code>
                        </mid:VatAmountType>
				</mid:VatAmount>
				 <mid:Quantity>10</mid:Quantity>
                  </mid:Total>
               </mid:GeneralTransferArea>
               <mid:Sellers>
                  <mid:Contragent>          
                     <mid:Inn>1535027572</mid:Inn>
                     <mid:Kpp>843301745</mid:Kpp>
                     <mid:OrganizationName>Публичное акционерное общество "Коньки"</mid:OrganizationName>       
                     <mid:OrganizationType>
                        <mid:Code>1</mid:Code>
                     </mid:OrganizationType>
                     <mid:ShortName>ПАО "Коньки"</mid:ShortName>
                  </mid:Contragent>
               </mid:Sellers>
               <!--Дата и номер документа-->
               <mid:ShortInfo>
                  <mid:Date>2020-02-25T10:46:47</mid:Date>
                  <mid:Number>123</mid:Number>    	             
               </mid:ShortInfo>
               <!-- Заполнение подписанта - обязательный узел в УПД -->
               <mid:Signers>
                  <mid:Signer>
                     <mid:AuthorityArea>
                        <mid:Code>1</mid:Code>
                     </mid:AuthorityArea>
                     <mid:AuthorityBase>Согласно доверенности</mid:AuthorityBase>
                     <mid:FullName>
                        <mid:FirstName>Подписантов</mid:FirstName>
                        <mid:LastName>Подписант</mid:LastName>
                     </mid:FullName>
                     <mid:Inn>1535027572</mid:Inn>
                     <mid:OrganizationName>ПАО Коньки</mid:OrganizationName>
                     <mid:OrganizationType>
                        <mid:Code>1</mid:Code>
                     </mid:OrganizationType>
                     <mid:Position>Директор</mid:Position>
                     <mid:SignerType>
                        <mid:Code>1</mid:Code>
                     </mid:SignerType>                      
                  </mid:Signer>
               </mid:Signers>
    			<mid:TransferArea>
                  <!--Необходимо заполнять "Содержание операции" и "Основание отгрузки товаров..." согласно 820 приказу -->
                  <mid:BasisDocuments>
                     <mid:BasisDocument>
                        <mid:Name>Без документа-основания</mid:Name>
                        <!--Если документ-основание есть, то необходимо заполнить в том числе дату документа-->                        
                     </mid:BasisDocument>
                  </mid:BasisDocuments>                  
                  <mid:TransferData>
                     <!--Содержание операции. Обязательно к заполнению:-->
                     <mid:Description>Услуги оказаны в полном объеме</mid:Description>                     
                  </mid:TransferData>
               </mid:TransferArea>
            </mid:Model>
            <mid:Options>
              <!--Необходимо заполнить отправителя и получателя для генерации полей ИдОтпр и ИдФайл:-->
              <mid:RecipientBoxId>5df37aed77014174a399bcdc16b15ad2@synerdocs.ru</mid:RecipientBoxId>
       	    <mid:SenderBoxId>730b6c5f92f74673a6431003780b822a@synerdocs.ru</mid:SenderBoxId>                   
               <mid:ValidateContent>true</mid:ValidateContent>
            </mid:Options>
         </syn:request>
      </syn:GenerateGeneralTransferSellerV2>
   </soapenv:Body>
</soapenv:Envelope>
```

Ответ:
```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <GenerateGeneralTransferSellerV2Response xmlns="http://synerdocs.ru">
         <GenerateGeneralTransferSellerV2Result xmlns:a="http://schemas.datacontract.org/2004/07/Midway.ObjectModel" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Status>
               <a:Code>0</a:Code>
               <a:Description>Операция выполнена успешно</a:Description>
               <a:Name>Success</a:Name>
            </a:Status>
            <a:ValidationResult i:nil="true"/>
            <a:GeneratedContent>
               <a:NamedContent>
                  <a:Content>PD94bWwgdmVyc2lvbj0iMS4wIiBlbmNvZGluZz0id2luZG93cy0xMjUxIj8+PNTg6esgeG1sbnM6eHNkPSJodHRwOi8vd3d3LnczLm9yZy8yMDAxL1hNTFNjaGVtYSIgeG1sbnM6eHNpPSJodHRwOi8vd3d3LnczLm9yZy8yMDAxL1hNTFNjaGVtYS1pbnN0YW5jZSIgyOTU4OnrPSJPTl9OU0NIRkRPUFBSXzJUUzVkZjM3YWVkLTc3MDEtNDE3NC1hMzk5LWJjZGMxNmIxNWFkMl8yVFM3MzBiNmM1Zi05MmY3LTQ2NzMtYTY0My0xMDAzNzgwYjgyMmFfMjAyMDAyMjZfOTFiOWEyNTYtMTFkMy00YTUxLTkxYjYtYWJhZmExZTk1YWQwIiDC5fDx1O7w7D0iNS4wMSIgwuXw8c/w7uM9IjEuMCI+PNHi0/fE7urO4e7wIMjkzvLv8D0iMlRTNzMwYjZjNWYtOTJmNy00NjczLWE2NDMtMTAwMzc4MGI4MjJhIiDI5M/u6z0iMlRTNWRmMzdhZWQtNzcwMS00MTc0LWEzOTktYmNkYzE2YjE1YWQyIj480eLO3cTO8u/wIM3g6OzO8OM9InN5bmVyZG9jcyIgyM3N3ss9Ijc3MjgwNzU5MjgiIMjk3cTOPSIyVFMiIC8+PC/R4tP3xO7qzuHu8D48xO7q8+zl7fIgys3EPSIxMTE1MTMxIiDU8+3q9uj/PSLR19TEzs8iIM/u1ODq8tXGPSLE7urz7OXt8iDu4SDu8uPw8+fq5SDy7uLg8O7iICji++/u6+3l7ejoIPDg4e7yKSwg7+Xw5eTg9+Ug6Ozz+eXx8uLl7e379SDv8ODiICjk7urz7OXt8iDu4SDu6uDn4O3o6CDz8evz4ykiIM3g6OzE7urO7/A9ItH35fIt9ODq8vPw4CDoIOTu6vPs5e3yIO7hIO7y4/Dz5+rlIPLu4uDw7uIgKOL77+7r7eXt6Ogg8ODh7vIpLCDv5fDl5OD35SDo7PP55fHy4uXt7fv1IO/w4OIgKOTu6vPs5e3yIO7hIO7q4Ofg7ejoIPPx6/PjKSIgxODy4Mjt9M/wPSIyNS4wMi4yMDIwIiDC8OXsyO30z/A9IjEwLjQ2LjQ3IiDN4Ojs3eru7dHz4dHu8fI9Is/AziAmcXVvdDvK7u386ugmcXVvdDsiPjzR4tH31ODq8iDN7uzl8NH31D0iMTIzIiDE4PLg0ffUPSIyNS4wMi4yMDIwIiDK7uTOysI9IjY0MyI+PNHiz/Du5CDK8ODy6s3g5+I9Is/AziAmcXVvdDvK7u386ugmcXVvdDsiPjzI5NHiPjzR4t7L0/cgzeDo7M7w4z0iz/Ph6+j37e7lIODq9uju7eXw7e7lIO7h+eXx8uLuICZxdW90O8ru7fzq6CZxdW90OyIgyM3N3ss9IjE1MzUwMjc1NzIiIMrPzz0iODQzMzAxNzQ1IiAvPjwvyOTR4j48L9Hiz/Du5D480eLP7urz7z48yOTR4j480eLey9P3IM3g6OzO8OM9Is/z4evo9+3u5SDA6vbo7u3l8O3u5SDO4fnl8fLi7iAmcXVvdDvB7vLo7e7qJnF1b3Q7IiDIzc3eyz0iMTEyMzI5MTk3NiIgys/PPSIxODIyNDQxNTciIC8+PC/I5NHiPjzA5PDl8T48wOTw0NQgyO3k5erxPSI2MzAwMDEiIMru5NDl4+ju7T0iNTQiINPr6PbgPSLK8ODx7fvpIO/w7vHv5eryIiAvPjwvwOTw5fE+PC/R4s/u6vPvPjwv0eLR99Tg6vI+PNLg4evR99Tg6vI+PNHi5eTS7uIgze7s0fLwPSIxIiDN4Ojs0u7iPSLT8evz4+gg7+4g7+Xw5eLu5+rlIOPw8+fgIOjnINDl8e/z4evo6uAgzO7w5O7i6P8sIOMg0PPn4OXi6uAsIPPrIMfg4u7k8erg/yAxLf8g4iDR4Ozg8PHq4P8g7uHr4PHy/Cwg4yDP7vXi6PHy7eXi7iwg8+sgyu7u7+Xw4PLo4u3g/ywg5+Dq4OcguTI3NzAxIiDOysXIX9Lu4j0iNzk2IiDK7uvS7uI9IjEwIiDW5e3g0u7iPSIxMDAiINHy0u7iweXnzcTRPSIxMDAwIiDN4OvR8j0iMjAlIiDR8tLu4tP3zeDrPSIxMjAwIj48wOr26Oc+PMHl58Dq9ujnPuHl5yDg6vbo5+A8L8Hl58Dq9ujnPjwvwOr26Oc+PNHz7M3g6z480fPszeDrPjIwMDwv0fPszeDrPjwv0fPszeDrPjwv0eLl5NLu4j48wvHl4+7O7+sg0fLS7uLB5efNxNHC8eXj7j0iMTAwMCIg0fLS7uLT983g68Lx5ePuPSIxMjAwIj480fPszeDrwvHl4+4+PNHz7M3g6z4yMDA8L9Hz7M3g6z48L9Hz7M3g68Lx5ePuPjzK7uvN5fLy7sLxPjEwPC/K7uvN5fLy7sLxPjwvwvHl4+7O7+s+PC/S4OHr0ffU4OryPjzR4s/w7uTP5fA+PNHiz+XwINHu5M7v5fA9ItPx6/Pj6CDu6uDn4O37IOIg7+7r7e7sIO7h+uXs5SI+PM7x7c/l8CDN4OjszvHtPSLB5ecg5O7q8+zl7fLgLe7x7e7i4O3o/yIgLz48L9Hiz+XwPjwv0eLP8O7kz+XwPjzP7uTv6PHg7fIgzuHrz+7r7T0iMSIg0fLg8vPxPSIxIiDO8e3P7uvtPSLR7uPr4PHt7iDk7uLl8OXt7e7x8ugiPjzeyyDIzc3eyz0iMTUzNTAyNzU3MiIgzeDo7M7w4z0iz8DOIMru7fzq6CIgxO7r5u09IsTo8OXq8u7wIj481MjOINTg7Ojr6P89Is/u5O/o8eDt8iIgyOz/PSLP7uTv6PHg7fLu4iIgLz48L97LPjwvz+7k7+jx4O3yPjwvxO7q8+zl7fI+PC/U4OnrPg==</a:Content>
                  <a:Name>ON_NSCHFDOPPR_2TS5df37aed-7701-4174-a399-bcdc16b15ad2_2TS730b6c5f-92f7-4673-a643-1003780b822a_20200226_91b9a256-11d3-4a51-91b6-abafa1e95ad0.xml</a:Name>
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
         </GenerateGeneralTransferSellerV2Result>
      </GenerateGeneralTransferSellerV2Response>
   </s:Body>
</s:Envelope>
```