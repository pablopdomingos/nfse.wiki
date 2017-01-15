## Geração de NFS-e

Esse serviço compreende a recepção do Lote de até 3 (três) RPS (Registro de Prestação de Serviços).

### Gerando o RPS

```java
RpsTomadorEndereco endereco = new TomadorEnderecoBuilder()
        .comLogradouro("Rua Teste")
        .comNumeroEndereco("100")
        .comBairro("Bairro Teste")
        .comCep("32000000")
        .comCodigoMunicipio("3118601")
        .comUf("MG")
        .build();

RpsTomadorContato contato = new TomadorContatoBuilder()
        .comTelefone("03100000000")
        .comEmail("email@gmail.com")
        .build();

RpsTomador tomador = new TomadorBuilder("documentoTomador")
        .comNome("Nome Teste")
        .comContato(contato)
        .comEndereco(endereco)
        .build();  

RpsPrestador prestador = new PrestadorBuilder("cnpjPrestador")
        .comInscricaoMunicipal("inscricaoMunicipalPrestador")
        .build();

RpsValores valores = new ValoresBuilder(valorServicos, aliquota)
        .comIssRetido(false)
        .build();

RpsServico servicoPrestado = new ServicoBuilder(valores, "1.05")
        .comCodigoCnae(0000000)
        .comCodigoMunicipio(3106200)
        .comCodigoTributacaoMunicipio("00000000")
        .comDiscriminacao("Discriminacao Servico")
        .build();

RpsInfo rpsInfo = new RpsInfoBuilder("100")
        .comNaturezaOperacao(NaturezaOperacao.TRIBUTACAO_MUNICIPIO)
        .optanteSimplesNacional(false)
        .comPrestador(prestador)
        .comServico(servicoPrestado)
        .comStatus(RpsStatus.NORMAL)
        .comTomador(tomador)
        .build();

Rps rps = new Rps(rpsInfo);

LoteRps loteRps = new LoteRpsBuilder("1000")
        .comCnpj("cnpjPrestador")
        .comInscricaoMunicipal("inscricaoMunicipalPrestador")
        .comVersao(LoteRpsVersao.V1_00)
        .addRps(rps)
        .build();

LoteRpsEnvio loteRpsEnvio = new LoteRpsEnvio(loteRps);

String xml = loteRpsEnvio.converterParaXml();
```

### Assinando o XML

Veja na página de [assinatura de XML com certificado digital](https://github.com/pablopdomingos/nfse/wiki/Assinar-XML-com-certificado-digital)

### Gerando cadeia de certificados da prefeitura de BH

Veja como [gerar arquivo de Cadeia de Certificados](https://github.com/pablopdomingos/nfse/wiki/Gerar-cadeia-de-certificados-da-PBH)

### Enviando Lote de RPS para prefeitura

```java
String nfseEmitida = WSPrefeitura.enviaLoteRps(xmlAssinado, config);
```