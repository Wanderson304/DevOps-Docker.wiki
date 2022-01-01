
**Comandos do dia a dia**

[Comandos mais usados](https://woliveiras.com.br/posts/comandos-mais-utilizados-no-docker/) <br>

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
