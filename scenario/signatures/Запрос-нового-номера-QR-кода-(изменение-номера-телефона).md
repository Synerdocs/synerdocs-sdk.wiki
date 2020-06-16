В ситуации когда необходимо сформировать новый QR-код для выпущенной ранее подписи следует использовать метод [[ReissueCertificateQrCode|ReissueCertificateQrCode]].

В запросе, помимо токена аутентификации и ящика организации, может быть указан [[ReissueCertificateQrCode.MobilePhoneNumber|ReissueCertificateQrCode_WithMobilePhoneNumberChange]] - необязательное поле, используется в случае если номер телефона для получения кода активации отличается от номера указанного в заявке.

[[ReissueCertificateQrCode.EmployeeId|ReissueCertificateQrCode_WithMobilePhoneNumberChangeForEmployee]] - необязательное поле, указывается если QR-код перевыпускается администратором для другого пользователя.