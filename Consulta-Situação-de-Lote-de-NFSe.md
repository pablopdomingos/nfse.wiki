## Consulta Situação de Lote de NFS-e

Esse serviço efetua a consulta da situação de um Lote de RPS já enviado.

### Gerando a consulta de Situação de Lote

```java
RpsPrestador prestador = new PrestadorBuilder("cnpjPrestador")
        .comInscricaoMunicipal("inscricaoMunicipalPrestador")
        .build();

LoteRpsConsultaSituacao consultaSituacaoLote = new LoteRpsConsultaSituacao("numeroProtocolo", prestador);

String xml = consultaSituacaoLote.converterParaXml();
```

### Config do certificado

Para esse serviço não é necessário assinar o XML

```java
CertificadoConfig config = new CertificadoConfigBuilder(TipoCertificado.A3_TOKEN, "senhaCertificado")
            .comAmbiente(NFSeAmbiente.PRODUCAO).build();
```

### Enviando Consulta para prefeitura

```java
String situacaoLoteRetornado = WSPrefeitura.consultaSituacaoLoteRps(xml, config);
```