## Consulta de NFS-e por período

Esse serviço efetua a consulta de várias NFS-e entre duas datas.

### Gerando a consulta

```java
RpsPrestador prestador = new PrestadorBuilder("cnpjPrestador")
        .comInscricaoMunicipal("inscricaoMunicipalPrestador")
        .build();

NFSeConsulta nfseConsulta = new NFSeConsulta(prestador, LocalDate.of(2016, 12, 1), LocalDate.of(2016, 12, 31));

String xml = nfseConsulta.converterParaXml();
```

### Config do certificado

Para esse serviço não é necessário assinar o XML

```java
CertificadoConfig config = new CertificadoConfigBuilder(TipoCertificado.A3_TOKEN, "senhaCertificado")
            .comAmbiente(NFSeAmbiente.PRODUCAO).build();
```

### Enviando Consulta para prefeitura

```java
String nfseRetornadas = WSPrefeitura.consultaNFSe(xml, config);
```
