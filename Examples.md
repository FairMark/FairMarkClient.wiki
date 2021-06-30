Создание клиентов

`
private void CreateClients()
{
TrueApiClient = new TrueApiClient(
                TrueApiUrl,
                new TrueApiCredentials()
                {
                    CertificateThumbprint = CertificateThumbprint
                });
            TAInteractionController.TrueApiClient.Tracer = Tracer;

var OmsApiClient = new OmsApiClient(
                OmsApiUrl,
                OmsAuthUrl,
                ProductGroupsOMS.milk,
                new OmsCredentials()
                {
                    CertificateThumbprint = CertificateThumbprint,
                    OmsID = OmsID,
                    OmsConnectionID = OmsConnectionID
                });
            SUZInteractionController.OmsApiClient.Tracer = Tracer;
}

        private void Tracer(string arg1, object[] arg2)
        {
            LogController.Logger.Debug($"#####{string.Join("; ", arg2)}");
        }

`