Welcome to the wordpress wiki!
***
- Primeiro é necessário que tenha a instalação do docker na máquina.
- No meu caso estou usando o centos7

### Instalação
1. [Instalação do Docker](https://docs.docker.com/engine/install/centos/)
2. Nesse projeto foi usado o docker-compose para executar facilmente o wordpress
 #### Instalação do docker-compose
[Instalação do Docker-compose](https://docs.docker.com/compose/install/)
 #### Após fazer essas instalações vamos a execução.

 ### Execução
1. Crie um diretório do projeto vazio

     `cd my_wordpress/`

2. Crie um arquivo .yml para que inicie seu wordpress e um MySQL para persistência de dados 

Segue link do arquivo [arquivo.yml ](https://github.com/Geovascordeiro/wordpress/blob/master/docker-compose.yml) 
3. Agora, execute o comando `docker-compose up -d ` quando executado, puxa as imagens do docker necessárias e inicia os contêineres do wordpress e do banco de dados.

**Nota**: O wordpress só funciona apenas em portas 80 ou 443. Se caso receba uma mensagem de erro sobre a vinculação a porta 80 ou 443 é provável que a porta que foi configurada já está em uso.

**No caso da execução desse projeto também foi usado o [Docker-machine](https://docs.docker.com/machine/)
***

4. Pode executar o comando `docker-machine ip MACHINE_VM`para obter o endereço da máquina, e em seguida abri-lo usando apenas o ip por exemplo : **http://IP**

5. Por fim ao acessar o endereço será mostrada a seguinte tela de instalação:

![](https://docs.docker.com/samples/images/wordpress-lang.png)


![](https://docs.docker.com/samples/images/wordpress-welcome.png)


6. Agora é só personalizar o seu site como desejar ! 

 ### Limpeza
O comando `docker-compose down` remove os contêineres e a rede padrão, mas preserva seu banco de dados.



