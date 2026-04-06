# Guia Rápido: Moodle com Ralph e Plugin xAPI

Este guia descreve como configurar e executar um ambiente de desenvolvimento local do Moodle e Ralph, criar um curso, instalar o plugin `logstore_xapi` e conectar os dois serviços.

## 1. Configuração Inicial (Executar apenas uma vez)

Na primeira vez que for configurar o ambiente, siga estes passos:

### 1. Iniciar o Moodle pela Primeira Vez
Siga as instruções baseadas no repositório oficial do [moodle-docker](https://github.com/moodlehq/moodle-docker). No terminal, exporte as variáveis e inicie os containers:

```bash
# 1. Clonar os repositórios (Moodle e Infraestrutura)
# Nota: Ajuste a versão do Moodle conforme necessário (ex: MOODLE_403_STABLE)
git clone -b MOODLE_403_STABLE git://git.moodle.org/moodle.git moodle
git clone [https://github.com/moodlehq/moodle-docker.git](https://github.com/moodlehq/moodle-docker.git) moodle-docker

# 2. Entrar na pasta do Docker (todos os comandos seguintes devem ser rodados daqui)
cd moodle-docker

# 3. Exportar variáveis de ambiente principais
export MOODLE_DOCKER_DB=mariadb
export MOODLE_DOCKER_WWWROOT=../moodle

# 4. Exportar variáveis de rede (Libera o acesso sem túnel SSH)
export MOODLE_DOCKER_WEB_HOST=192.168.2.20
export MOODLE_DOCKER_WEB_PORT=0.0.0.0:8000

# 5. Configurar o arquivo config.php na pasta da aplicação
cp config.docker-template.php $MOODLE_DOCKER_WWWROOT/config.php

# 6. Subir os containers
bin/moodle-docker-compose up -d

# 7. Aguardar o banco de dados inicializar completamente
bin/moodle-docker-wait-for-db

# Nota: Após configurar e usar, você pode desligar o ambiente com:
bin/moodle-docker-compose down
```

### 2\. Acessar e Instalar o Moodle

1.  Abra seu navegador e acesse: http://localhost:8000.
2.  Siga as instruções de instalação apresentadas na tela.
3.  Quando solicitado, configure o fuso horário (**Timezone**) para: `America/Sao_Paulo`.

-----

## 2\. Uso Diário

Para iniciar o ambiente em execuções futuras (após a configuração inicial), use apenas o seguinte comando:

```bash
make start
```

## 3\. Configuração do Curso

Após a instalação, você precisa de um curso para trabalhar.

### Opção A: Importar um Curso Pronto (Recomendado)

1.  **Baixar o Curso:**
    Acesse o link abaixo para baixar um curso de exemplo (*Python para Iniciantes*) do Moodle.net:

      * [Download: Python for Beginners](https://moodle.net/resource/uHFOlHUh/python-for-beginners)

2.  **Desativar a Restauração Assíncrona:**
    Isso é importante para evitar *timeouts* em ambientes de teste locais.

      * Vá para: **Administração do site \> Cursos \> Backups \> Configuração de backup/restauração assíncrona**.
      * Desmarque a opção: "Executar a restauração em segundo plano" (*Enable asynchronous restore*).
      * Salve as mudanças.

3.  **Restaurar o Curso:**

      * Vá para: **Administração do site \> Cursos \> Restaurar curso**.
      * Faça o upload do arquivo `.mbz` que você baixou.
      * Siga os passos e, na seção "Restaurar neste curso", escolha a opção para **Restaurar como um novo curso**.
      * Conclua o processo.

### Opção B: Criar um Curso Manualmente

Se preferir, crie um curso do zero em:
**Administração do site \> Cursos \> Gerenciar cursos e categorias**.

-----

## 4\. Instalação do Plugin `logstore_xapi`

Siga os passos abaixo para adicionar o plugin xAPI ao seu Moodle.

1.  **Baixar o Plugin:**

      * Acesse a página oficial: [Logstore xAPI - Moodle Plugins](https://moodle.org/plugins/logstore_xapi).
      * Baixe a versão `2025021100` (ou a mais recente compatível com sua versão do Moodle).

2.  **Instalar via Interface do Moodle:**

      * Vá para: **Administração do site \> Plugins \> Instalar plugins**.
      * Arraste o arquivo `.zip` do plugin para a área de upload e clique em **Instalar plugin do arquivo ZIP**.

### Solução de Problemas: Erro de Permissão (Write access check)

Se você encontrar um erro de permissão durante a instalação, siga os passos abaixo no seu terminal:

1.  **Liste os Contêineres em Execução:**

    ```bash
    docker ps
    ```

    *A saída será semelhante a:* `a1b2c3d4e5f6 moodle-docker-web-1 moodle-web-1`

    > Anote o **NOME** do contêiner do Moodle (ex: `moodle-web-1`).

2.  **Acesse o Terminal do Contêiner:**
    Substitua `<nome_do_container>` pelo nome que você anotou.

    ```bash
    docker exec -it <nome_do_container> bash
    ```

3.  **Corrija as Permissões dentro do Contêiner:**
    Execute os comandos abaixo para ajustar o dono dos diretórios `html` e `moodledata`:

    ```bash
    chown -R www-data:www-data /var/www/html
    chown -R www-data:www-data /var/www/moodledata
    ```

4.  **Saia do Contêiner e Tente Novamente:**
    Digite `exit` e tente instalar o plugin novamente pelo navegador.

-----

## 5\. Instalação do Ralph LRS

1.  **Pré-requisitos:**
    Fique atento às notas [preliminares da documentação oficial](https://github.com/openfun/ralph#%EF%B8%8F-quick-start-guide-run-the-lrs-server).

2.  **Clonar o Repositório:**

    ```bash
    git clone https://github.com/openfun/ralph.git
    ```

3.  **Correção de Dependência (Em caso de erro):**
    Se houver erro de versão, edite o arquivo `pyproject.toml`.

    **De:**

    ```toml
    backend-es = [
        "elasticsearch[async]>=8.0.0,<9.0.0",
    ]
    ```

    **Para:**

    ```toml
    backend-es = [
        "elasticsearch[async]~=8.0.0",
    ]
    ```

4.  **Iniciar o Servidor:**

    ```bash
    make run
    ```

-----

## 6\. Conexão entre Moodle e Ralph

Para que o Moodle consiga enviar dados para o Ralph (estando ambos em Docker), eles precisam compartilhar a mesma rede.

### 1\. Criar e Conectar a Rede Compartilhada

Execute os comandos abaixo no terminal para criar uma rede e conectar os contêineres em execução.
*(Substitua `ralph_container` e `moodle_container` pelos nomes reais dos seus contêineres, obtidos via `docker ps`)*.

```bash
# Criar a rede
docker network create ralph-moodle-net

# Conectar o container do Ralph à rede
docker network connect ralph-moodle-net ralph-app-1

# Conectar o container do Moodle à rede
docker network connect ralph-moodle-net moodle-web-1
```

### 2\. Configurar o Plugin Logstore xAPI no Moodle

Vá para as configurações do plugin `logstore_xapi` no Moodle e preencha com os dados abaixo:

  * **Endpoint:** `http://ralph-app-1:8100/xAPI/statements`
    *(Nota: `ralph-app-1` é o nome do serviço/container do Ralph na rede Docker)*
  * **Username:** `ralph` (padrão)
  * **Password:** `secret` (padrão)

