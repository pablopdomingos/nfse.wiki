## Geração de NFS-e

Esse serviço compreende a recepção do Lote de até 3 (três) RPS (Registro de Prestação de Serviços).

### Gerando o Lote RPS

Veja um exemplo de geração de um RPS com dados fictícios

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

RpsEnvio nfseEnvio = new RpsEnvio(loteRps);

String xml = nfseEnvio.converterParaXml();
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

### Enviando RPS para prefeitura

```java
String nfseEmitida = WSPrefeitura.enviaRps(xmlAssinado, config);
```