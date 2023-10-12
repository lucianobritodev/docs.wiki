## Comandos Básicos

<code>docker pull NOME_DA_IMAGEM</code>: Baixa ou atualiza uma imagem<br>
<code>docker run NOME_DA_IMAGEM</code>: Cria e roda um container a partir da imagem especificada<br>
<code>docker run -d NOME_DA_IMAGEM</code>: Cria e roda um container em background<br>
<code>docker run -e VARIAVEL_DE_AMBIENTE NOME_DA_IMAGEM</code>: Cria e roda um container com uma variável de ambiente no container<br>
<code>docker run --name NOME_DO_CONTAINER NOME_DA_IMAGEM</code>: Cria e roda um container com o nome especificado<br>
<code>docker run -p PORTA_HOST:PORTA_CONTAINER NOME_DA_IMAGEM</code>: Cria e roda um container permitindo fazer o espelhamento de portas da máquina local para o container<br>
<code>docker run -p VOLUME_HOST:VOLUME_CONTAINER NOME_DA_IMAGEM</code>: Cria e roda um container permitindo fazer o espelhamento de volumes da máquina local para o container<br>
<code>docker rmi ID_OU_NOME_DA_IMAGEM</code>: Remove uma imagem docker<br>
<code>docker system prune</code>: Remove todas as imagens que não estão sendo asocciadas a algum container<br>
<code>docker start ID_OU_NOME_DA_IMAGEM</code>: Roda um container já criado<br>
<code>docker stop ID_OU_NOME_DA_IMAGEM</code>: Pára a execução de um container<br>
<code>docker rm ID_OU_NOME_DA_IMAGEM</code>: Remove um ou mais containers<br>
<code>docker kill ID_OU_NOME_DA_IMAGEM</code>: Mata o processo de um container<br>
<code>docker inspect ID_OU_NOME_DA_IMAGEM</code>: Lista todas as informações do container<br>
<code>docker ps</code>: Lista todos os containers que estão em execução<br>
<code>docker ps -a</code>: Lista todos os containers inclusive os que não estão em execução<br>

## Criação Padrão de Containers

```shell
docker run -e VARIAVEL_DE_AMBIENTE=teste --name NOME_DO_CONTAINER -p PORTA_DA_MAQUINA_HOST:PORTA_CONTAINER -d NOME_DA_IMAGEM
```

## Acessando o Terminal do Container

```shell
docker exec -it CONTAINER_ID bash
```