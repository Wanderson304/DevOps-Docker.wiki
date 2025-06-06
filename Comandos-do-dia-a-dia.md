
**Comandos do dia a dia**

[Comandos mais usados](https://woliveiras.com.br/posts/comandos-mais-utilizados-no-docker/) <br>
[Mastering Docker Commands](https://www.linkedin.com/posts/ahmedalibutt_docker-basic-command-activity-7313855357691346944-pau3?utm_source=share&utm_medium=member_desktop&rcm=ACoAABqKUYEBO8NPZt0ea8wSQhKXlrVQhQ5Qf-o) - [[TOP]] <br>
[Comandos explicados](https://www.linkedin.com/posts/ahmedalibutt_docker-notes-activity-7329751353696645121-NurL?utm_source=share&utm_medium=member_desktop&rcm=ACoAABqKUYEBO8NPZt0ea8wSQhKXlrVQhQ5Qf-o) - [[TOP]]

![image](https://github.com/user-attachments/assets/4726db19-adf4-407f-81f3-e19f5f3271c5) <br>
Fonte: [Igo Ferreira](https://www.linkedin.com/posts/iagoferreirati_siga-me-para-mais-dicas-sobre-cloud-devops-activity-7336455521429774337-s2x2?utm_source=share&utm_medium=member_desktop&rcm=ACoAABqKUYEBO8NPZt0ea8wSQhKXlrVQhQ5Qf-o) <br>

- Exibir informações do cluster: _docker system info_ <br>
- Pesquisar por uma imagem: _docker search [nome da sua imagem]_ <br>
- Baixar uma imagem: docker _image pull [nome da imagem]_ <br>
- listar imagens: _docker container ls_ <br>
- Iniciar/criar um container, após baixa-la: docker run -d nome_repositorio/nome_da_imagem  <br>
[[Pode adicionar outros argumentos como rede, volumes e etc...]]

- listar networks: _docker network ls_ <br>
- listar volumes: _docker volume ls_ <br>
- Listar todos os containers que estão rodando: _docker container ls_ <br>
- Listar todos os containers Up e parados: _docker ps -a_ <br>
- Listar todos os containers que estão [[rodando]] ou [[parados]]: _docker container ls -a_ <br>
- Listar o ID de todos os containers que estão [[rodando]] ou [[parados]]: _docker container ls -aq_
- Listar container que não estão sendo mais usados/parados: _docker container ls -a_ <br>
- Listar fazer pesquisa por um container especifico: _docker ps -a | grep nginx_ <br>
- Criar um container no modo iterativo: _docker container run -it ubuntu /bin/bash_  - [[Já inicia dentro do S.O]] <br>
- Iniciar um container no modo shell (acessar o container): docker start -ai [Id_container] - [[Já inicia dentro do S.O]]<br>
- Iniciar um container: _docker run -it -d nome_do_container_ // [[ -it e -d roda em segundo plano e não ficamos preso no container. Pode resumer assim -dit ]] <br>
- Iniciar um container e depois matar: _docker run --rm -it nome_do_container_ // [[ --it mata o conteiner depois que ele realizar seu proposito ]] <br>
- Rodar um container definindo o nome e hostname: _docker container run -dit --name debian1 --hostname c1 debian_
- Rodar um container super Mário: docker container run -it -p 8080:8080 pengbai/docker-supermario <br>
- Rodar um container: _docker start [id_do_container]_ <br>
- Rodar um container em execução com segundo plano: _docker container run -d [ Nome da imagem]_ - [[Fica rodando]] <br>
- Rodar um comando dentro de um container sem precisar etsar dentro dele: docker container exec [nome_do_conteiner] [comando_linux] <br>
- [[Iniciar]] um container: _docker start [id_do_container]_ <br>
- [[Iniciar um container]] em modo interativo: docker start -ai [ID_CONTAINER]] - [[Acessar o sistema do container]] <br>
- [[Iniciar todos os containers]] do servidor: [[docker container start  $(docker container ls -aq)]] <br>
- [[Parar]] um container: _docker stop [id_do_container]_ <br>
- [[Parar todos os containers]] do servidor: [[docker container stop  $(docker container ls -aq)]] <br>
- Acessar um container: _docker container attach (id_container ou nome_container)_** <br>
- Acessar um container em modo interativo: _docker exec -it CONTAINER_ID /bin/bash_ - [[Com bash]]<br>
- Acessar um container em modo interativo: _docker exec -it CONTAINER_ID /bin/sh_ - [[Com sh]]<br>
- Acessar um container em modo interativo sem permissão de root: _docker exec -u [usuario] -it CONTAINER_ID /bin/bash _ - [[bash ou sh]]<br>
- Sair de dentro de um container: _ctrl+d ou digitar exit_<br>

- Excluir imagens não utilizadas: _docker image prune_ <br>
- Excluir imagem docker rmi [NOME_IMAGEM] <br>
- Excluir todas as imagens: _docker image rm $(docker image ls -q)_ <br>
- Excluir todas as imagens de forma forçada: _docker image rm -f $(docker image ls -q)_ <br>
- Excluir todos os conitainer de forma forçada: _docker container  rm -f $(docker container  ls -aq)_ <br>
- Excluir um container: docker container rm [nome] ou [ID] do container <br>
- Excluir todos os container que estão [[rodando]] ou [[parados]] // [[Opção 01]]: docker container rm $(docker container ls -aq)   <br>
- Excluir todos os container que estão [[rodando]] ou [[parados]] // [[Opção 02]]: docker container ls -aq | xargs docker container rm <br>
- Exibir logs do container: _docker container logs [nome_do_container]_ <br>
- Exibir o histórico de criação de uma imagem: _docker image history [nome_da_imagem]_ <br>
- Exibir detalhes de uma imagem inspecionar informações de uma imagem: _docker image inspect [nome_da_imagem]_ <br>
- Construir uma imagem a partir do Dockerfile: _docker build -t [nome-da-imagem] ._ (O ponto significa diretório atual) <br>
- Construir criar uma imagem a partir de outra imagem: <br>
  _docker container commit [nome_imagem_existente] [nome_imagem_que_sera_gerada]_ <br>
- Salvar e impacotar uma imagem criada: <br>
  _docker image save [nome_da_imagem_que_quer_salvar] -o [caiminho_onde_será_salva/nome_atribuido].tar
- Carregar uma imagem local: _docker image load -i [nome_da_imagem_local]_ <br>
- Pesquisrar item usando o inspect: 
  _docker image inspect debian -f "{{ json .[NOme_do_item_dentro_do_espect }}" | jq_  // [[ Verificar se o jq estar instalado ]] <br>
- Exibir o local onde ficam as imagem (No Ubuntu) <br>
  _ls -l /var/lib/docker/image/overlay2/layerdb/sha256 <br>
- Filtrar imgens pelo repositório [[Opção 01]]<br>
  _docker image ls | head -n1; docker image ls | grep [nome_do_repositorio_local] // [[ O head -n1 retorna o cabeçario da lista de imagens ]] <br> 
- Filtrar imgens pelo repositório [[Opção 02]]<br>
_docker image ls | egrep "REPOSITORY|[nome_do_repositorio_local]"

-- Construir a imagem do Docker após montalo <br>
docker build -t [Nome_da_imagem]:1.0 .

-- Subir um container a partir da imagem <br>
docker run -tid --name [nome_do_container] [caminho_da_imagem]:1.0 

-- Disponibilizar a imaem para produção. <br>
docker build <br>
docker push <br>

-- Adiconar a imagem ao servidor de produção <br>
docker pull <br>
docker run <br>

-- Entrar em um cantainer <br>
docker exec -ti nome_do_container bash <br>

-- Entrar em um cantainer usando outro processo do docker<br>
-- É como entar em outra instancia do docker mas com todos os arquivos da instância original. <br>
docker attach -ti nome_do_container bash <br>

-- Forçar a remoção de um contaiber <br>
docker container rm -f [nome do container] <br>

-- Apagar containers que já morreram <br>
docker rm -v $(docker ps -a -q -f status=exited) <br>

-- Apagar imagens soltas <br>
docker rmi $(docker images -f dangling=true -q) <br>

-- Apagar todos containers <br>
docker rm -f $(docker container ls -a -q) <br>

-- Limpando volumes esquecidos <br>
docker run -v /var/run/docker.sock:/var/run/docker.sock -v /var/lib/docker:/var/lib/docker -rm martin/docker-cleanup- volumes <br> 

-- Acessar o container <br>
docker container attach [nome do container] <br>

-- Executar um comando dentro do container sem precisar entrar dentro dele <br>
docker container exec [Nome do container] [Comando] <br>

-- Exibir contaiber que estão rodando <br>
docker container ls  <br>

-- Exibir container que já foram executados <br>
docker container ls -a <br>

-- [Copiar arquivos para dentro do container](https://www.youtube.com/watch?v=nChxlWTDAak&list=PL4ESbIHXST_TJ4TvoXezA0UssP1hYbP9_&index=3&t=3247s) - Em 57:14
