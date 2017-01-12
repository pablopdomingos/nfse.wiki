## Consulta de NFS-e

Esse serviço efetua a consulta de uma NFS-e a partir do número de RPS que a gerou. 

### Gerando a consulta

```java

RpsPrestador prestador = new PrestadorBuilder("cnpjPrestador")
        .comInscricaoMunicipal("inscricaoMunicipalPrestador")
        .build();

RpsConsulta rpsConsulta = new RpsConsulta(new RpsIdentificacao("numeroRPS"), prestador);

String xml = rpsConsulta .converterParaXml();
```

### Config do certificado

Para esse serviço não é necessário assinar o XML

```java
CertificadoConfig config = new CertificadoConfigBuilder(TipoCertificado.A3_TOKEN, "senhaCertificado")
            .comAmbiente(NFSeAmbiente.PRODUCAO).build();
```

### Enviando Consulta para prefeitura

```java
String nfseRetornada = WSPrefeitura.consultaNFSe(xml, config);
```