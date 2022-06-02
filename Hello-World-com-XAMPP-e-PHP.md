Neste tutorial, vamos criar uma das aplicações mais simples que existem, um "Hello World". Um aplicação "Hello World" simplesmente exibe essa mensagem. Apesar de simples, é o primeiro passo para nos ambientarmos em uma nova linguagem ou estrutura de desenvolvimento.

> Antes de começar, lembre de estar com Apache executando. Você pode conferir isso accesando o XAMPP Control Panel.

# A pasta htdocs

A pasta `htdocs` é onde ficam armazenados todos os arquivos do nosso servidor. Geralmente ela fica armazenada em `C:\xampp\htdocs\`. Podemos acessá-la através do XAMPP Control Panel, clicando no botão "Explorer":

![image](https://user-images.githubusercontent.com/17753656/171540627-e5f526a1-c8a9-4d44-a1cd-d7e84d51bfee.png)

Ao abrir a pasta pela primeira vez, podemos ver alguns arquivos. São esses arquivos que montam a página que visualizamos ao acessar `localhost`:

![image](https://user-images.githubusercontent.com/17753656/171541201-18c25348-d7ce-4570-83f4-b59ae8f00cc4.png)

Podemos apagá-los sem nenhum problema, mas para este curso vamos manter os arquivos ali já que essa página contém alguns links úteis para nós.

## Criando a pasta do nosso projeto

Como não queremos alterar ou deletar os arquivos que já existem, vamos criar uma nova pasta para armazenar a nossa aplicação. Essa pasta se chamará `hello-world` e estará inicialmente vazia.

Ao acessar o endereço `http://localhost/hello-world/`, podemos ver um resultado como o seguinte:
![image](https://user-images.githubusercontent.com/17753656/171541881-055c9954-61b1-496b-ac3f-4f8b3c94766f.png)

O que aconteceu é que servidor está tentando listar os arquivos que existem dentro da pasta `hello-world`. Como não existe nenhum arquivo, nada é listado. Para testar, crie um arquivo dentro dessa pasta chamado `teste.php, recarregue a página no seu navegador. Veja que seu arquivo já foi listado: 

![image](https://user-images.githubusercontent.com/17753656/171542175-0d24a4a2-236c-4369-ba1c-a01fa6b6c9f4.png)

Essa listagem consegue exibir até mesmo pastas. Se criar uma pasta chamada `minha-pasta` dentro de `htdocs/hello-world/` teremos o seguinte resultado:

![image](https://user-images.githubusercontent.com/17753656/171542419-57da82aa-74f6-4352-a7b9-0ccf982b8e70.png)

Entretanto, não esperamos ver uma estrutura de pasta ao acessar uma URL, certo? Poderíamos, é claro, buscar pela URL `localhost/hello-world/teste.php`. Entretanto, essa não é uma prática tão comum assim. Normalmente, definirmos um arquivo a ser aberto automaticamente ao acessar sua pasta.

## Arquivos index.php

Por padrão, a grande maioria dos servidores web está configurada para tratar arquivos chamados `index` como o padrão. Isto é, quando o usuário acessar uma pasta, o servidor automaticamente vai buscar se existe um arquivo `index` dentro dela e exibi-lo. 

> O nome do arquivo é configurável, entretanto, é estremamente comum usarmos o nome `index`

Para vermos o servidor usando o index automaticamente, basta renomearmos o arquivo `teste.php` para `index.php`:
![image](https://user-images.githubusercontent.com/17753656/171543033-9efa0a3c-0309-4c06-b662-c1a49e45934b.png)

## Hello World

Finalmente, vamos exibir a mensagem `Hello World`. Para isso, abra o arquivo em um editor de código (VSCode, por exemplo) e use a função `echo` para exibir a mensagem:

```{php}
<?php
    echo "Hello World";
?>
```

![image](https://user-images.githubusercontent.com/17753656/171543229-11c6c5ee-2169-4bcd-8e7d-bba14f465673.png)




