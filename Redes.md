**Redes**

[Doc de redes](https://docs.docker.com/network/) <br>
[Doc Network CLI](https://docs.docker.com/engine/reference/commandline/network/) <br>

[Docker network - comunicação entre containers](https://www.youtube.com/watch?v=ZKqcKU1itnU&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=11) <br>
[O funcionamento de Docker Network](https://pt.stackoverflow.com/questions/221398/o-funcionamento-de-docker-network) <br>
[Entendendo a rede no Docker](https://stack.desenvolvedor.expert/appendix/docker/rede.html) <br>
[Docker: Trabalhando com network](https://medium.com/dockerbr/docker-trabalhando-com-network-64d0bf66263f) <br>
[Docker - class 04: Creating Networks (bridge)](https://www.youtube.com/watch?v=yQSBZoZWAbk) <br>
[Conceitos rede Docker | Curso Docker #05](https://www.youtube.com/watch?v=YkLgYhVNPUY&list=PLg7nVxv7fa6dxsV1ftKI8FAm4YD6iZuI4&index=5) <br>
[Gerenciando redes Docker | Curso Docker #06](https://www.youtube.com/watch?v=5huKTRhI5x4) <br>
[Como usar DNS em containers Docker | Curso Docker #07](https://www.youtube.com/watch?v=0OzLFvklZas&list=PLg7nVxv7fa6dxsV1ftKI8FAm4YD6iZuI4&index=7) <br>

[Docker - aula 04: Criando Redes **(bridge)**. Como criar redes no Docker? Docker faz NAT?](https://www.youtube.com/watch?v=yQSBZoZWAbk) <br>
[Live de containers - Redes em containers Docker na Prática](https://www.youtube.com/watch?v=1lDACNgWyHM) <br>
[Dominando o Docker Network: Conectando containers da maneira certa](https://www.youtube.com/watch?v=PyQxzZrdGHk) <br>
[Rede no Docker, você precisa saber disso o quanto antes](https://www.youtube.com/watch?v=_Mhg3UbkAbs) <br>

**Outros**

[Docker and iptables](https://docs.docker.com/network/iptables/) <br>

**Comandos**

Iniciar um container em uma porta especifica <br>
- Conecta a porta 80 do host local a na porta 80 do container <br>
[[docker run --rm --name=apache -p 80:80 httpd]] <br>
[Referencia](https://www.youtube.com/watch?v=TQF_Sz_o9uc&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=3) <br>

Iniciar um container em uma rede especifica <br>
- Cuidado aqui ele pega uma porta aleatória <br>
[[docker run --rm --name=apache --network="host" -P httpd]] <br>
[Referencia](https://www.youtube.com/watch?v=TQF_Sz_o9uc&list=PLN_FLtIvNW0mo63rPdFBgL_UP5wF5eWLT&index=3) <br>






