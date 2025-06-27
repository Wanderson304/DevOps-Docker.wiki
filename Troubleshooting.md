**Troubleshooting**

[Doc troubleshooting]() <br>
[Docker container logs](https://docs.docker.com/reference/cli/docker/container/logs/) <br>

[????]() <br>

**Outros**

Exibir informações sobre configurações do Docker instalado
- docker system info

Local padrão de arquivos do Docker
- ls-l /var/lib/docker

Exibir log de uma imagem ou  container 
- Examinar logs de um container <br>
[[docker logs nome_container]]

- Exibir tamanho da imagem <br>
[[docker image history nome_imagem]]

Exibir estrutura e informações de um container
- Abri detalhe em um arquivo .json <br>
[[docker inspect nome_container]]

Exibir estrutura e informações de uma imagem e filtrar por um termo
[[docker image inspect nome_imagem -f "{ .RootFS}"

Exibir estrutura e informações de uma imagem e com formatação em .Json <br>
- [[Obs:]] necessário instalar o utilitário  jq ( apt-get install jq -y) <br>
[[docker image inspect nome_imagem -f "{{json .RootFS}}" | jq]] 




