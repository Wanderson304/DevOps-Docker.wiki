
**Comandos do dia a dia**

-- Construir a imagem do Docker após montalo <br>
$ docker build -t [Nome_da_imagem]:1.0 .

-- Subir um container a partir da imagem <br>
$ docker run -tid --name [nome_do_container] [caminho_da_imagem]:1.0 

-- Disponibilizar a imaem para produção. <br>
$ docker build <br>
$ docker push <br>

-- Adiconar a imagem ao servidor de produção
$ docker pull <br>
$ docker run <br>