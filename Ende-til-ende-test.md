


## Verifiser at meldingen er lastet opp i altinn

>  <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ns="http://www.altinn.no/services/ServiceEngine/Broker/2015/06" xmlns:ns1="http://schemas.altinn.no/services/ServiceEngine/Broker/2015/06">
>    <soapenv:Header/>
>    <soapenv:Body>
>       <ns:GetAvailableFilesBasic>
>          <ns:systemUserName>2422</ns:systemUserName>
>          <ns:systemPassword>ROBSTAD1</ns:systemPassword>
>          <ns:searchParameters>
>             <!--Optional:-->
>             <ns1:ExternalServiceCode>v3888</ns1:ExternalServiceCode>
>             <!--Optional:-->
>             <ns1:ExternalServiceEditionCode>70515</ns1:ExternalServiceEditionCode>
>             <ns1:FileStatus>Uploaded</ns1:FileStatus>
>           
>             <ns1:Reportee>910077473</ns1:Reportee>
>          </ns:searchParameters>
>       </ns:GetAvailableFilesBasic>
>    </soapenv:Body>
> </soapenv:Envelope>