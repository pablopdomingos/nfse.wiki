## Consulta Situação de Lote de NFS-e

Esse serviço permite obter as NFS-e que foram geradas a partir do Lote de RPS enviado, quando o processamento ocorrer sem problemas; ou obter a lista de erros e/ou inconsistências encontradas nos RPS.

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
String loteRetornado = WSPrefeitura.consultaLote(xml, config);
```