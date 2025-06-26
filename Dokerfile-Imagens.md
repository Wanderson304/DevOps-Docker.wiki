**Dokerfile/Imagens**

[Doc Dockerfile](https://docs.docker.com/engine/reference/builder/) <br>
[Doc Dockerfile reference](https://docs.docker.com/engine/reference/builder/) <br>

[[Sempre construir imagens com Linux alpine]] 

[Criando sua própria imagem no Docker](https://stack.desenvolvedor.expert/appendix/docker/criandoimagem.html) <br>
[Build YOUR OWN Dockerfile, Image, and Container - Docker Tutorial](https://www.youtube.com/watch?v=SnSH8Ht3MIc) <br>

[Dockerfile parte 1 | Descomplicando o Docker](https://www.youtube.com/watch?v=bJUccjvkPg4) <br>
[Dockerfile parte 2 | Descomplicando o Docker](https://www.youtube.com/watch?v=CSqY_Ofroxc) <br>
[Compartilhe suas imagens com o mundo - Docker Hub](https://www.youtube.com/watch?v=dHlQticyiKw&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=13) <br>

[Time #2: Como criar imagens no [#DOCKER]](https://www.youtube.com/watch?v=hGoT467L9NY) <br>
[Docker - Criando imagens](https://www.youtube.com/watch?v=t9kc5W1UaTA) <br>
[Como fazer um Dockerfile otimizado para Golang](https://www.youtube.com/watch?v=uDCzxwFT2-w) <br>
[Docker Tutorial #3 - Criando imagens de container com Dockerfiles](https://www.youtube.com/watch?v=pf7-3jHXEz0) <br>
[CRIANDO UMA IMAGEM DOCKER](https://www.youtube.com/watch?v=qIGxp9k3b1w) <br>
[Criando imagem docker com apache e php.](https://www.youtube.com/watch?v=TgEopJ5qBrw) <br>
[Day-02 - 15 - Images e o commit | Descomplicando o Docker](https://www.youtube.com/watch?v=DX8p6KZdorc) <br>
[Tudo em 1 só Container | Como criar imagem Docker com PHP, NGINX e SUPERVISOR e upar no Docker Hub](https://www.youtube.com/watch?v=YIme54Zu-mI) <br>
[Criando Imagens no Docker (2020) - Docker para SysAdmin](https://www.youtube.com/watch?v=ohYVhZpITx4) <br>
[**Docker + Github - Criando Imagens de Forma Automática**](https://www.youtube.com/watch?v=oSbH9Iz5U_0) - [[TOP]] <br>
[COMO GERAR SUA PRÓPRIA IMAGEM NO DOCKER - DOCKERFILE](https://www.youtube.com/watch?v=deWO-hWvBG0) <br>
[Verificar espaço no servidor que está sendo usado por imagens do Docker](https://www.youtube.com/watch?v=PKzmlOygdXY&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=19) - [[TOP]]  <br>
[Cópiar arquivo do container para o host](https://www.youtube.com/watch?v=pLXLA-r1OsE&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=18) - [[Em 06:40]] <br>
[Utilizando ARG, ENV e IF no Dockerfile](https://www.youtube.com/watch?v=svuMc7LB2k0&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=19) <br>

**Outros**

[Criar imagem e enviar para Docker Hub](https://web.dio.me/track/formacao-kubernetes/course/criando-imagens-personalizadas-com-o-docker/learning/466e982b-bf07-4831-ba8b-90bca9a6e35d?autoplay=1) - [[TOP]] <br>

- Local padrão das magens do Docker <br>
  /var/lib/docker/image/overlay2/layerdb/sha256

- Construir uma imagem a partir do Dockerfile: _docker build -t [seu_user_docherhub/[nome-da-imagem] ._ <br>
  [[(O ponto significa diretório atual mas pode apontar o caminho onde o arquivo Dockerfile estar)]] <br>

- Construir uma imagem a partir do Dockerfile porém ignorando o cache: _docker build --no-cache -t [seu_user_docherhub/[nome-da-imagem] ._ <br>
  [[(O --no-cache criara imagem do zero não reaproveitado o cache já armazenado)]] <br>

- Construir uma imagem a partir do Dockerfile local: _docker image build -t [nome-da-imagem] ._ <br>
  [[(O ponto significa diretório atual mas pode apontar o caminho onde o arquivo Dockerfile estar)]] <br>

- Enviar imagem para o Dockerhub: <br>
  [[ 1º Fazer login do Dockerhub ]] <br>
  docker login -u [[ seu_user_do_dockerhub ]] <br>
  // para deslogar user [[ docker logout ]] <br>
  [[ 2º Adicionar uma tag a imagem: ]]<br>
  docker image tag [nome_da_imagem_que_vai_enviar] [seu_user_docker_huber]/[nome_da_imagem_que_vai_enviar]:[uma_tag] <br>
  [[ 3º Enviar a imagem para o seu Dockerhub: ]] <br>
  docker image push [seu_user_docker_huber]/[nome_da_imagem_que_vai_enviar]:[a_tag_da_imagem] <br>

Criar uma imagem a partir d eoutra
- Toda estrutura será copiada e criado um novo ID <br>
[[docker commit imagem_existente nome_da_nova_imagem]]

Localizar/pesquisar uma imagem especifica | pesquisa <br>
- Pesquisa por uma imagem existente <br>
[[docker image ls | grep nome_ou_parte_do_nome ]] <br>

Exportar imagem
- Imagem será compactada para .tar <br>
- Você deve definir com qual nome a imagem será salva 
- a extensão que deve ser usada é .tar
[[docker save nome_da_imagem > /caminho_do_local_da_imagem/nome_salvo.tar]]

Importar 
- Imagem será descompactada de um arquivo .tar <br>
[[docker load < /caminho_do_local_da_imagem/nome_salvo.tar]] <br>

Localizar uma imagem especifica usando o nome ou parte do nome <br>
- Você pode digitar o nome completo da imagem ou parte dele uma letra que contem o nome da imagem procurada <br>
docker ps -a | grep nome_da_imagem

Localizar um container especifico usando o nome ou parte do nome <br>
- Você pode digitar o nome completo do container ou parte dele uma letra que contem o nome da imagem procurada <br>
docker container ls -a | grep nome_da_imagem

Remover uma imagem
- remove uma imagem especifica <br>
[[docker image rm nome da imagem]]

Remove todas as imagens localmente
- Cuidado isso apaga as imagens armazenada localmente <br>
[[docker image rm -f $(docker image ls -q) ]] <br>

Remove todos os imagens localmente
- Cuidado isso apaga os imagens armazenada localmente <br>
[[docker container rm -f $(docker container ls -aq)]] <br>

Gerar/copilar uma imagem com base em um arquivo Dockerfile 
- O arquivo Dockerfile, no exemplo Dockerfile_dev, precisar estar no diretório onde o comando será executado <br>
- Para gerar uma imagem sem usar o cahce use o parametro --no-cache, logo após o biuld <br>
[[docker build -f Dockerfile_dev -t php_mysqli:7.2-apache .]]






  
