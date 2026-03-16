# NGINX

Aprofundando conceitos em Nginx, com os cursos abaixo, da Alura:
- NGINX: servidor Web, Proxy Reverso e API Gateway - [link](https://cursos.alura.com.br/course/nginx-servidor-web-proxy-reverso-api-gateway) 
- NGINX Parte 2: performance, FastCGI e HTTPS - [link](https://cursos.alura.com.br/course/nginx-parte-2-performance-fastcgi-https)


## Instalação
https://nginx.org/

## Comandos
```bash
# executar nginx (localhost:8080)
nginx

# exibir o menu de ajuda + exibe o caminho padrão dos arquivos
nginx -h

# verifica a sintaxe
nginx -t

# recarrega as configurações do servidor
nginx -s reload



```

## Explicação de Configurações

`listen`: é a porta em que o servidor está ouvindo;


`location /`: qualquer url que chegar, irá bater nessa configuração do location; No caso podemos especificar urls especificas como `"location /home"`;


`root`: é o caminho onde os arquivos estão configurados;

`index`: é o arquivo que será exibido (ele precisa estar no caminho informado em root);

`proxy_pass`: redireciona a requisição para outro endereço 

`error_page`: faz um redirecionamento para uma pagina de erro configuravel;

`access_log`: configurando logs (formatação e saida);

`proxy_set_header`: podemos adicionar um cabeçalho personalizado;

`$`: o $ é usado para referenciar variaveis

`weight`: pessos, de cada 5 requisições 2 vão para o servico1 e 1 para o servico2;

`round robin`: conceitual...distribuir requisições de forma alternada entre os servidores;

`backup`: é um servidor de backup que só é chamado quando o serviço principal está fora;

`fail_timeout`: é tipo o retry de microsserviços;

`health_check`: verificação de saude do serviço (só disponivel na versão paga);
> OBS: todos os itens personalizados, devem começar com X

`gzip`: compactar arquivos;
> OBS: há um bom ganho em arquivos de css, em img nem tanto

`gzip_types`: especificar o tipo dos arquivos a serem compactados;

`keep-alive`: sinaliza para o navegador manter a conexão aberta com servidor. Com as propriedades `timeout` e `max`, da pra configurar o mínimo de tempo (seg) em que a conexão permanecerá aberta, e o máximo de requisições que pode ser feita para aquela conexão;

`ssl_certificate`: certificado publico;

`ssl_certificate_key`: certificado privado, com a chave para validar a criptografia;

> Tutorial para gerar o certificado [Link](https://sadique.io/blog/2012/06/05/managing-security-certificates-from-the-console-on-windows-mac-os-x-and-linux/)

`HTTPS 443`: a porta padrão da conexão https é a 443;

```bash

server {
    listen 8001;
    server_name localhost;
    access_log c:/pipi/popo/folder/logs/servico1.log

    location {
        root c:/pipi/popo/folder/servico1;
        index index.html;
        health_check;
    }

    error_page 404 400 401 /erro.html;
}

server {
    listen 8001;
    server_name localhost;
    access_log c:/pipi/popo/folder/logs/servico2.log

    location {
        root c:/pipi/popo/folder/servico2;
        index index.html;
    }

    error_page 404 400 401 /erro.html;
}
```

### nginx.conf

No exemplo abaixo, temos uma `/` no final da URL `8001/`, isso faz com que o serviço seja redirecionado direto para a URL acessada.

Por exemplo: <br>
-> Eu tento acessar a url `teste`, por causa da barra, o redirecionamento será `http://localhost:8001/teste`

-> Sem a barra (só `8001`) o redirecionamento fica `http://localhost:8001/servico1/teste`

```bash
location /servico1 {
    proxy_pass http://localhost:8001/
}

http {
    ...
    log_format main 'Remote Addr: $http_x_real_ip, '
                    'Time: [$time_local], '
                    'Request: "$request", '
                    'Status: $status';
}
```

### load-balancer.conf
```bash 

upstream servicos {
    #server localhost:8001 weight=2;
    server localhost:8001 fail_timeout=60s;
    server localhost:8002 backup;
}

server {
    listen 8003;
    server_name localhost;

    location / {
        proxy_pass http://servicos;
        proxy_set_header X-Real-IP $remote_addr;
    }    
}
```

### performance.conf
```bash 

server {
    listen 8005;
    root c:/pipi/popo/folder/performance;
    index index.html;
    gzip on;
    gzip_types text/css;
    add_header Keep-Alive "timeout=5, max=1000";
    ssl_certificate c:/caminho/certificado.crt;
    ssl_certificate_key c:/chaminho/certificado.key;

    location ~ \.jpg$ {
        expires 30d;
        add_header Cache-Control public;
    }
}

server {
    listen 8005;
    root c:/pipi/popo/folder/performance;
    index index.html;
    gzip on;
    gzip_types text/css;
    add_header Keep-Alive "timeout=5, max=1000"

    location ~ \.jpg$ {
        expires 30d;
        add_header Cache-Control public;
    }
}
```

