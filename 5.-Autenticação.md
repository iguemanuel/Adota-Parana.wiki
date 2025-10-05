## Vídeo apresentação

Link: -----------------

## Autenticação: Área administrativa e Área do usuário

A estrutura da plataforma foi construída para atender a dois perfis distintos: administradores e usuários finais. Com base nisso, o sistema foi segmentado em uma Área Administrativa, focada no controle e gerenciamento de dados, e uma Área do Usuário. Para isso, utiliza-se:

* Cadastro de usuários com armazenamento de dados no sistema.
* Login com autenticação segura de e-mail e senha (utilizando *hashing*).
* Verificação de permissão para acesso exclusivo da área de administrador.
* Uso de mensagens de status (*Flash Messages*) para informar o usuário sobre suas ações.

### Link para o Pull Request

O desenvolvimento desta funcionalidade pode ser encontrado no seguinte Pull Request:

* **[Pull Request](-------------------------)**

### Populate do Banco de Dados

Para popular o banco de dados com os usuários de teste (um administrador e um usuário padrão), siga os passos abaixo:

1.  Navegue até o diretório raiz do projeto.
2.  Execute o seguinte comando no terminal:

    ```bash
    ./run db:reset
    ```

    ```bash
    ./run db:populate
    ```

### Dados de Acesso

Após executar o populate, utilize as seguintes credenciais para acessar as diferentes áreas do sistema:

| Perfil       | Email           | Senha    |
|--------------|-----------------|----------|
| **Admin**    |`admin@gmail.com`| `123456` |
| **User**     |`user@gmail.com` | `123456` |