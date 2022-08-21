**Exemplos**

**Iniciando o nginx com volume persistente dentrodo caminho /usr/share/nginx/ da imagem** <br>

_Aqui a imagem nginx vai consumir o arquivo html que estar dentro do caminho /usr/share/nginx/_<br>
_Tudo que estiver no diretório atual(PWD) do servidor Docker será fixando no caminho /usr/share/nginx/ daimagem_. <br>
_Tambem estamos escolhendo a versão da imagem nginx:[[1.19.10-alpin]]_ 

docker run -it -d -p 8000:80 -v $(pwd):/usr/share/nginx/html nginx:1.19.10-alpine