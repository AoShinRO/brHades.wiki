
# Guia de Instalação do brhades no Debian 10

Este guia cobre como instalar o brhades no Debian 10. Para versões anteriores do Debian, pode ser necessário alterar a lista de pacotes necessários. Versões mais antigas não serão abordadas neste guia.

O código que você deve executar em seu console/aplicativo SSH está escrito assim.

Este guia abrange a instalação via CLI e não inclui instruções para instalar um ambiente de desktop para uso com um servidor VNC.

## Pré-requisitos

### Em Geral
- Um entendimento básico de sistemas operacionais baseados em Linux.
- Um entendimento básico da ferramenta SSH Putty.
- Um entendimento básico de MySQL (ou RDBMS em geral).
- Um entendimento básico de quando usar o usuário root e quando usar um shell de usuário padrão.
- Um entendimento básico de que "se a princípio você não tiver sucesso, procure nos fóruns" será sua salvação em caso de erros.

### Debian 10
Você deve garantir que seu sistema esteja atualizado executando primeiro: 
```bash
apt-get update
```

## Instalando Requisitos

Precisamos das seguintes aplicações para compilar o brhades no Debian 10:

```bash
apt-get install git make libmariadb-dev libmariadbclient-dev libmariadbclient-dev-compat gcc g++ zlib1g-dev libpcre3-dev
```

Você pode instalar as aplicações acima e qualquer outra aplicação a seguir como root, e depois vamos mudar para um usuário padrão mais adiante no guia.

Se você não se sentir confortável editando arquivos no Vim, você deve instalar o nano:

```bash
apt-get install -y nano
```

## MySQL

Para as instruções de instalação do MySQL, consulte a página de instalação relevante.

## O Repositório de Código

O brhades utiliza git para controle de versão e hospeda o repositório git no Github.

### Clonando

Você pode obter a versão mais recente do brhades digitando o seguinte comando. Isso colocará o brhades em uma pasta chamada brhades no seu diretório home, mas você é livre para mudá-la para o que desejar:

```bash
git clone https://github.com/AoShinRO/brHades.git ~/brhades
```

### Atualizando

Para puxar as atualizações mais recentes do brhades, você pode fazer o seguinte:

```bash
git pull
```

## Compilando o Código

Há várias etapas que você precisará realizar agora para executar o brhades. Você primeiro precisa executar o "script de configuração" para garantir que tudo está funcionando como deveria e para construir os arquivos make necessários.

```bash
./configure
```

O próximo comando não é essencial toda vez que você compila, mas ajuda a garantir que os caches sejam removidos durante a compilação.

```bash
make clean
```

E então, finalmente, vamos compilar o código do servidor.

```bash
make server
```

Possivelmente, você pode precisar usar `chmod` em seus binários do servidor para torná-los "executáveis".

```bash
chmod a+x login-server && chmod a+x char-server && chmod a+x map-server && chmod a+x web-server
```

### Recompilando o Código

Recompilar é o mesmo que compilar. Você pode simplificar o código em uma única linha, se desejar.

```bash
./configure && make clean && make server
```

## Iniciando o brhades

O método fornecido para executar o brhades funcionará perfeitamente, mas a preferência pessoal deste autor é mostrada abaixo como um método alternativo.

### Método Fornecido

Use os seguintes comandos:

**Para Iniciar:**

```bash
./athena-start start
```

**Para Parar:**

```bash
./athena-start stop
```

**Para Reiniciar:**

```bash
./athena-start restart
```

Se você receber um erro semelhante ao seguinte:

```
-bash: ./athena-start: /bin/sh^M: bad interpreter
```

Você pode instalar o `dos2unix` com `apt-get install dos2unix` e depois executar `dos2unix athena-start`.

Agora você poderá usar `./athena-start start` após `chmod a+x athena-start`.

### Método Alternativo

Primeiramente, instale o `screen`:

```bash
apt-get install -y screen
```

Você pode então manter todos os seus consoles separados rodando em segundo plano e chamá-los individualmente sempre que desejar.

Primeiro, crie as sessões:

```bash
screen -dmS login
screen -dmS char
screen -dmS map
screen -dmS web
```

Então você pode se conectar a cada um individualmente assim:

```bash
screen -r login
```

Quando você estiver dentro da sessão, vá para a sua pasta do brhades e inicie o login-server, por exemplo:

```bash
cd ~/brhades && ./login-server
```

Isso deve iniciar o login-server. Para se desanexar da sessão enquanto mantém o login-server em execução, você precisará segurar a tecla Ctrl no seu teclado e depois pressionar as teclas A e D ao mesmo tempo. Então, faça o mesmo para os outros servidores. Se você quiser encerrar qualquer um dos seus servidores, precisará retomar a sessão (`-r`) e então pressionar Ctrl + C.

Para garantir que suas sessões ainda estão rodando, você pode usar:

```bash
screen -ls
```

O que irá gerar uma saída semelhante a:

```
[athenauser@vps-ba60c6aa ~]$ screen -ls
There are screens on:
        32121.login      (Detached)
        4146.web         (Detached)
        4115.map         (Detached)
        4088.char        (Detached)
4 Sockets in /var/run/screen/S-athenauser.
```

## Conexões

Se você acabou de iniciar seus servidores e recebe alguns erros, não se preocupe, é porque você ainda não os configurou.

Temos um guia útil aqui que irá guiá-lo sobre o que você precisa alterar para colocar seus servidores em funcionamento com sucesso.
