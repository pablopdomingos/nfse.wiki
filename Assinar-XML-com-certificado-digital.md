## Assinar XML com certificado digital

### Certificado A1

Para assinar um xml com um certificado A1 é necessário passar o caminho do certificado na Configuração.

```java
CertificadoConfig config = new CertificadoConfigBuilder(TipoCertificado.A1, "senhaCertificado")
            .comCaminhoCertificadoCliente("C:/certificado/certificado.pfx")
            .comCaminhoCadeiaDeCertificados("c:/certificado/nfse-bh.cacerts")
            .comAmbiente(NFSeAmbiente.HOMOLOGACAO)
            .build();

AssinaturaDigital assinatura = new AssinaturaDigital(config);
        
String xmlAssinado = assinatura.assinarXML(xml), config);
```

### Certificado A3 Token

```java
CertificadoConfig config = new CertificadoConfigBuilder(TipoCertificado.A3_TOKEN, "senhaCertificado")
            .comCaminhoCadeiaDeCertificados("c:/certificado/nfse-bh.cacerts")
            .comAmbiente(NFSeAmbiente.HOMOLOGACAO)
            .build();

AssinaturaDigital assinatura = new AssinaturaDigital(config);
        
String xmlAssinado = assinatura.assinarXML(xml), config);
```

### Certificado A3 Cartão

```java
CertificadoConfig config = new CertificadoConfigBuilder(TipoCertificado.A3_CARD, "senhaCertificado")
            .comCaminhoCadeiaDeCertificados("c:/certificado/nfse-bh.cacerts")
            .comAmbiente(NFSeAmbiente.HOMOLOGACAO)
            .build();

AssinaturaDigital assinatura = new AssinaturaDigital(config);
        
String xmlAssinado = assinatura.assinarXML(xml), config);
```