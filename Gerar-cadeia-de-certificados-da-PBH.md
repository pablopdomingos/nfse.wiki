## Gerar cadeia de certificados da PBH

```java
FileUtils.writeByteArrayToFile(new File("c:/certificado/nfse-bh.cacerts"), NFSeGeraCadeiaCertificados.geraCadeiaCertificados("senha"));
```