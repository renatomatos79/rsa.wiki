# RSA passo a passo

## Basicamente existem duas formas de se criptografar uma mensagem:
* ### Simétrica (Symmetric Encryption):
Este modelo requer que ambas as partes remetente e destinatário (sender/receiver) conheçam a chave que será usada para encriptar/desencriptar a mensagem enviada. Ou seja, a chave precisa ser compartilhada, protegida e mantida em sigilo contra uma terceira pessoa. <br/>
**Ponto forte**: velocidade durante o processo de criptografia <br/>
**Ponto fraco**: ambas as partes precisam manter em segredo e compartilhar a chave usada para a criptografia

* ### Assimétrica ou chave pública (Asymmetric Encryption):
Neste modelo temos duas chaves: uma _publica_ que poderá ser distribuida com os seus parceiros e que desejam enviar dados criptografados para sua aplicação. E outra _privada_ que deverá ser mantida em segurança apenas pela sua aplicação. <br/>
Vamos a um exemplo prático: Geramos duas chaves "_public key_" e "_private key_". Nesta hora mantemos em segurança a chave privada ou "private key". Daí uma aplicação externa deseja enviar os dados para sua API com o conteúdo da mensagem encriptada. Somente sua api poderá acessar a chave privada, mantida em segurança, para então descriptografar o conteúdo enviado pela aplicação cliente. <br/>
Neste modelo temos uma_ Master Key_ responsável pela geração simultâneas das chaves "_pública_" e "_privada_" então podemos dizer que estas estão _**matematicamente relacionadas**_, mas nenhuma delas poderá ser gerada apartir de uma outra _Master Key_. Vale lembrar que a **Master Key** responsável pela geração das duas chaves deverá ser destruída após a construção do par "_public_" e "_private_".
**Ponto forte**: Se torna mais elegível do que um modelo simétrico quando você deseja trocar dados entre criptografados entre aplicações distintas pois não há necessidade de se compartilhar a chave <br/>
**Ponto fraco**: Este modelo é bem mais lento que o modelo simétrico

## Gerando o par de chaves:
### Tamanho
Precisamos definir o tamanho: 512, 1024, 2048, 4096, etc.
Quanto maior o tamanho da chave mais lento será o processo associado a criptografia mas por um lado você poderá encriptar um maior volume de dados.

`var rsa = new RSAHelper(512);`

### Gerando o par de chaves
`var publicKey = rsa.PublicKey();` <br/>
`var privateKey = rsa.PrivateKey();`

### Criptografando a mensagem
var encript = rsa.EncryptString("Renato Matos", publicKey);

### Desencriptando a mensagem
var decript = rsa.DecryptString(encript, privateKey);

### Vídeo mostrando a aplicação em execução
[Video apresentando o projeto](https://www.youtube.com/watch?v=b9Gb9v675YI&list=PL4G9uRWxf6dYhXMZ2lo5KFJMw1VDe_gFY)







