# Guia Rápido: Moodle com Ralph e Plugin xAPI

Este guia descreve como configurar e executar um ambiente de desenvolvimento local do Moodle e Ralph, criar um curso e instalar o plugin `logstore_xapi`.

## 1. Configuração Inicial (Executar apenas uma vez)

Na primeira vez que for configurar o ambiente, siga estes passos:

1.  **Iniciar o Moodle pela Primeira Vez:**
    Este script irá criar os volumes, redes e contêineres necessários.
    ```bash
    sh run_moodle_first_time.sh
    ```

2.  **Iniciar o Ralph:**
    Execute o script para iniciar o serviço do Ralph.
    ```bash
    sh run_ralph.sh
    ```

3.  **Acessar e Instalar o Moodle:**
    * Abra seu navegador e acesse: [http://localhost:8000](http://localhost:8000)
    * Siga as instruções de instalação na tela.
    * Quando solicitado, configure o fuso horário (Timezone) para: `America/Sao_Paulo`.

---

## 2. Uso Diário

Para iniciar o ambiente em execuções futuras, use apenas o seguinte comando:

```bash
sh run_moodle.sh

```

> **Nota:** Aguarde alguns instantes para os serviços subirem completamente antes de acessar o `localhost:8000`.

-----

## 3\. Configuração do Curso

Após a instalação, você precisa de um curso para trabalhar.

### Opção A: Importar um Curso Pronto (Recomendado)

1.  **Baixar o Curso:**
    Acesse o link abaixo para baixar um curso de exemplo (Python para Iniciantes) do Moodle.net:

      * [[Download: Python for Beginners](https://moodle.net/resource/uHFOIHUh/python-for-beginners)](https://moodle.net/resource/uHFOIHUh/python-for-beginners)

2.  **Desativar a Restauração Assíncrona:**
    Isso é importante para evitar *timeouts* em ambientes de teste.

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

## 4\. Instalação do Plugin logstore\_xapi

Siga os passos abaixo para adicionar o plugin xAPI ao seu Moodle.

1.  **Baixar o Plugin:**

      * Acesse a página oficial do plugin: [[Logstore xAPI - Moodle Plugins](https://moodle.org/plugins/logstore_xapi)](https://moodle.org/plugins/logstore_xapi)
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

    *A saída será algo como:*
    `a1b2c3d4e5f6   moodle-docker-web-1   moodle-web-1`

    > Anote o **NOME** do contêiner do Moodle (ex: `moodle-web-1`).

2.  **Acesse o Terminal do Contêiner:**
    Substitua `<nome_do_container>` pelo nome que você anotou.

    ```bash
    docker exec -it <nome_do_container> bash
    ```

    *Exemplo:* `docker exec -it moodle-web-1 bash`

3.  **Corrija as Permissões dentro do Contêiner:**
    Execute os dois comandos a seguir para ajustar o dono dos diretórios `html` e `moodledata`:

    ```bash
    chown -R www-data:www-data /var/www/html
    chown -R www-data:www-data /var/www/moodledata
    ```

4.  **Saia do Contêiner:**

    ```bash
    exit
    ```

5.  **Tente Novamente:**
    Volte para a tela de instalação de plugins do Moodle no seu navegador e tente instalar o plugin novamente. O erro de permissão deve ter sido resolvido.

