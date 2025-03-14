**Armazenamento**

[Doc Gerenciamento de dados no Docker](https://docs.docker.com/storage/) <br>
[Doc Volumes](https://docs.docker.com/storage/volumes/) <br>

[Gerenciando Discos/Volumes e liberando espaço](https://www.youtube.com/watch?v=PKzmlOygdXY&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=18) <br>
[Entendendo armazenamento no Docker](https://stack.desenvolvedor.expert/appendix/docker/armazenamento.html) <br>
[Como funciona volumes em containers Docker | Curso Docker #08](https://www.youtube.com/watch?v=Y02f4hj0yDU&list=PLg7nVxv7fa6dxsV1ftKI8FAm4YD6iZuI4&index=8) <br>
[Trabalhando com volumes](https://www.youtube.com/watch?v=2S3XDGlYD4g&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=3) - [[TOP]]<br>

[Entendendo volumes Docker de uma vez por todas | Curso Docker #09](https://www.youtube.com/watch?v=StQYXkFgeeA&list=PLg7nVxv7fa6dxsV1ftKI8FAm4YD6iZuI4&index=9) <br>
[03 - Conceito geral de Volumes no Docker](https://bernardolankheet.medium.com/03-conceito-geral-de-volumes-no-docker-6d8b08abdc2a) <br>
[Utilizando volumes no Docker](https://www.youtube.com/watch?v=gU_3fW2VFPc) <br>
[Entendendo volumes Docker de uma vez por todas | Curso Docker #09](https://www.youtube.com/watch?v=StQYXkFgeeA) <br>
[Volume (volume) de uso básico do Docker para gerenciar dados de aplicativos](https://www.codetd.com/pt/article/12944396) <br>
[Como usar corretamente Docker Volumes | Nunca mais perca seus dados em containers](https://www.youtube.com/watch?v=x0nmvY0m9HY) <br>
[Trabalhando com volumes no Docke](https://www.youtube.com/watch?v=2S3XDGlYD4g&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=2) - [[TOP]]<br>

**Persistência de dados**

[Persistência de dados](https://www.youtube.com/watch?v=2S3XDGlYD4g&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=2) - [[TOP]] <br>
[Docker: Persistência de Dados e Configurações](https://docker-unleashed.readthedocs.io/aula2.html#aula-2-docker-persistencia-de-dados-e-configuracoes) <br>

**Outros**

[????]() <br>

**Comandos**

Criar um container com um volume chamado dados no modo leitura e escrita no container<br>
- O volume dados será criado no host local  no caminho /home/root <br>
- E no container o volume será criado em / (basta digitar ls para localisar o volume dados) <br>
- Tudo que você salvar no volume Dados será encontrado no container e vice-versa <br>
[[docker run -it --rm --name=server -v /home/root/dados/:/dados ubuntu]]

<br>

Criar um container com um volume chamado dados no modo somente leitura no container<br>
- O volume dados será criado no host local  no caminho /home/root <br>
- E no container o volume será criado em / (basta digitar ls para localisar o volume dados) <br>
- Tudo que você salvar no volume Dados será encontrado no container e vice-versa <br>
[[docker run -it --rm --name=server -v /home/root/dados/:/dados:ro ubuntu]]

<br>

Inspecionar um volume <br>
- Verificar detalhes de um volume  <br>
[[docker volume inspect nome_volume]]

