Ficou decidido entre Peter e Igor que a melhor opção por hora, tendo em vista a decisão de cartórios brasileiros, em particular a Uniproof, que os padrões de integridade do AddressForAll serão baseados no 


## Justificativas para não ser double
O principal justificativa para o uso do "double" nos cartórios e no Bitcoin foi a garantia de sigilo. No Instituto AddressForAll, que prima pela transparência, todas as certificações são relativas a documentos públicos, de modo que até mesmo o tamanho do arquivo é incluso como metadado, não é segredo. Tendo isso em vista, são três motivos técnicos importantes que justificam a preferência pelo "hash puro" em detrimento do "double":

1. Sem tenho um *digest* SHA256 **sempre** posso aferir (por "calculadora criptográfica") a partir dele o seu *double*. O inverso não, portanto é preferível preservar a informação original. 

2. O **"double" [é criptograficamente redundante](https://crypto.stackexchange.com/q/58542/42893)**, representando portanto apenas um gasto inútil de CPU. 

3. **Com o double não será reconhecido** por qualquer navegador, ver por exemplo https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity

