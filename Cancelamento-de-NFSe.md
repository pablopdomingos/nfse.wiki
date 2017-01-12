## Cancelamento de NFS-e

Esse serviço permite o cancelamento direto de uma NFS-e sem substituição da mesma por outra. 

### Gerando o Pedido de Cancelamento

Veja um exemplo de um Pedido de Cancelamento com dados fictícios

```java
NFSeIdentificacao identificacaoNFSe = new IdentificacaoNFSeBuilder()
          .comCnpj("cnpjPrestador")
          .comInscricaoMunicipal("inscricaoMunicipalPrestador")
          .comNumero("numeroNFSe")
          .comCodigoMunicipioIbge("0000000")
          .build();
      
NFSeInfPedidoCancelamento infCancelamento = new PedidoCancelamentoInfBuilder()
          .comCodigoCancelamento(CodigoCancelamento.SERVICO_NAO_CONCLUIDO)
          .comNFSeIdentificacao(identificacaoNFSe)
          .build();
      
NFSePedidoCancelamento pedido = new NFSePedidoCancelamento(infCancelamento);
      
NFSeCancelamento nfseCancelamento = new NFSeCancelamento(pedido);

String xml = nfseCancelamento.converterParaXml();
```

### Assinando o XML

Para assinar o XML você precisará de um certificado digital A1 ou A3.

```java
CertificadoConfig config = new CertificadoConfigBuilder(TipoCertificado.A3_TOKEN, "senhaCertificado")
            .comAmbiente(NFSeAmbiente.PRODUCAO).build();
        
AssinaturaDigital assinatura = new AssinaturaDigital(config);

String xmlAssinado = assinatura.assinarXML(xml);
```

### Gerando cadeia de certificados da prefeitura de BH

Para a comunicação com o WebService da prefeitura é necessário gerar o arquivo que contém a cadeia de certificados.

```java
FileUtils.writeByteArrayToFile(new File("c:/certificado/nfse-bh.cacerts"), NFSeGeraCadeiaCertificados.geraCadeiaCertificados("senha"));
```

### Enviando Pedido de Cancelamento para prefeitura

```java
String confirmacaoCancelamento = WSPrefeitura.cancelaNFSe(xmlAssinado, config);
```
