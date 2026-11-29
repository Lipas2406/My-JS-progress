# Banco de Dados com Windows Forms .NET, C# e ADO.NET (aula sem código)

Sessão de estudo de 29/11/2026. Tópicos Especiais em ADS, Unidade III. Anotações de estudo.

## 1. Modo conectado vs. modo desconectado no ADO.NET

- **Modo conectado:**
  - A conexão com o banco de dados é aberta permanentemente até o término da aplicação, e qualquer alteração ocorre
    diretamente na base.
  - Esse modelo permite que tenhamos sempre a informação atualizada, ideal para sistemas com mudanças constantes de
    dados, tipo controle de estoque.
- **Modo desconectado:**
  - Deixa uma cópia da base na memória local, onde as modificações são feitas na memória.
  - Ao término da aplicação, podemos conectar na base e atualizar as informações, e só fica perigoso quando um monte de
    usuários faz alterações nas mesmas cópias.

## 2. Métodos de execução de comandos

Executando comandos SQL (`ExecuteReader`, `ExecuteScalar`, `ExecuteNonQuery`) no ADO.NET.

- **`ExecuteReader`:** executar consultas que retornam linhas/registros, típico em comandos `SELECT`.
- **`ExecuteScalar`:** consultas que retornam um único valor, tipo um comando `SELECT` que calcula uma soma ou
  agregação.
- **`ExecuteNonQuery`:** para aqueles comandos que não retornam valor, como um comando `INSERT` ou `UPDATE`/`DELETE`.

## 3. Vantagens da arquitetura baseada em XML no ADO.NET

- **Segurança:** um firewall não consegue bloquear um arquivo texto, e já que o ADO.NET é baseado em XML, as portas dos
  firewalls não são problema.
- **Escalabilidade:** o tempo de manipulação dos dados diminui porque o `DataSet` trabalha com dados desconectados, e a
  escalabilidade se mantém estável mesmo que esteja com vários acessos simultâneos.
- **Performance / Interoperabilidade:** no ADO.NET, a transmissão de dados é feita em XML, permitindo comunicação com
  diversas plataformas e aplicativos.
