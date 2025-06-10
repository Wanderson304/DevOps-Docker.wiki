**Docker Compose**

[Doc Docker Compose](https://docs.docker.com/compose/) <br>
[Doc Docker Compose references](https://docs.docker.com/compose/reference/) <br>
[Como Instalar Docker no CentOS + Docker Compose](https://www.hostinger.com.br/tutoriais/como-instalar-docker-compose-centos) - [[TOP]] <br>

[Curso de Docker - 12 Docker Compose](https://www.youtube.com/watch?v=qjbErW6l0Y0&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=12) <br>
[Aprenda a usar o Docker Compose](https://www.youtube.com/watch?v=wmDs9D3aBHk) - [[Base]] - OK <br>
[Docker Compose na prática (Fácil)](https://www.youtube.com/watch?v=HxPz3eLnXZk) - [[Base]] - OK <br>
[Docker e Docker Compose do zero ao Deploy](https://www.youtube.com/watch?v=yb2udL9GG2U&t=3s) - ... <br>
[Curso de Docker - 12 Docker Compose](https://www.youtube.com/watch?v=qjbErW6l0Y0)
[Docker Compose para Iniciantes: Minicurso Gratuito Completo!](https://www.youtube.com/watch?v=c57vlYjiKU4)
[**Criando um ambiente com Docker e Docker Compose + Api + NodeJs + MongoDB**](https://www.youtube.com/watch?v=mxOKzS3zqHc)
[Deploy do Docker compose para o Kubernetes](https://www.youtube.com/watch?v=gDHmxPlVRZ0)
[Curso Docker Compose](https://www.youtube.com/watch?v=YySwaSv6mPo&list=PL2CDwGO3NdfNvDTyKX9H8hRoi-c8VVrz2)

[Docker e docker-compose na prática](https://www.youtube.com/watch?v=YlYTnRRDRyM) <br>
[Dicas rápidas para o docker-compose, por Fabio L. Janiszevski](https://www.youtube.com/watch?v=F48KPT8mpUU) <br>

**Instalação**

[Como Instalar Docker no CentOS + Docker Compose](https://www.hostinger.com/br/tutoriais/como-instalar-docker-compose-centos) <br>

**Outros**

[Como usar varios arquivos Docker compose](https://chatgpt.com/share/6847dc1e-ec74-8001-862c-e9224db15243) <br>
[Como usar um arquivo .env no Docker Compose](https://www.warp.dev/terminus/docker-compose-env-file) - [[TOP]] <br>
[Ambiente de Desenvolvimento com Docker e Docker Compose | Master Class](https://www.youtube.com/watch?v=3Z7riTP0M14) <br>
[Docker + ReactJS tutorial: Development to Production workflow + multi-stage builds + docker compose](https://www.youtube.com/watch?v=3xDAU5cvi5E&t=20s) <br>
[How to dockerize NodeJS and MongoDB application using docker-compose](https://www.youtube.com/watch?v=vm3YfOHf_Cc&t=8s) <br>
[Communication between multiple docker-compose projects](https://stackoverflow.com/questions/38088279/communication-between-multiple-docker-compose-projects) - [[TOP]] <br>

**Exemplos de arquivos compose**

[Docker compose Wordpress](https://github.com/marcelogomesrp/curso_docker/tree/main/12_docker_compose) <br>

**Comandos**

Executar arquivo de imagem:  <br>
[[Roda em primeiro plano]] <br>
docker-compose up

Executar arquivo de imagem: <br>
[[Roda em segundo plano]] <br>
docker-compose up -d

Acessar um container: <br>
[[O Bash precisa estar instalado]] <br>
docker-compose exec [[nome_contaiber]] bash 

listar todos os containers: <br>
docker-compose ps -a

Iniciar todos os containers:  <br>
docker-compose start

Parar todos os containers: <br>
docker-compose stop

Para e remove os containers: <br>
docker-compose down

Mostra o logs do containers: <br>
docker-compose logs

Define o números de réplicas de um container: <br>
docker-compose scale

Executar um comando dentro de um container <br>
Docker-compose run container comando 

Derruba tudo e sobe os serviços novamente <br>
docker compose down



