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

Veja na página de [assinatura de XML com certificado digital](https://github.com/pablopdomingos/nfse/wiki/Assinar-XML-com-certificado-digital)

### Gerando cadeia de certificados da prefeitura de BH

Veja como [gerar arquivo de Cadeia de Certificados](https://github.com/pablopdomingos/nfse/wiki/Gerar-cadeia-de-certificados-da-PBH)

### Enviando Pedido de Cancelamento para prefeitura

```java
String confirmacaoCancelamento = WSPrefeitura.cancelaNFSe(xmlAssinado, config);
```
