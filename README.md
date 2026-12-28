# DevBook Web

Interface web de uma rede social no estilo do Twitter, escrita em **Go** com templates HTML, Bootstrap e jQuery. Os dados vêm da [dev-book-api](https://github.com/LucasBarbosaRocha/dev-book-api).

[Vídeo de demonstração](https://youtu.be/BF60wRh9cDc)

Projeto de estudo, baseado neste [curso da Udemy](https://www.udemy.com/course/aprenda-golang-do-zero-desenvolva-uma-aplicacao-completa/).

## Funcionalidades

- Cadastro, login e logout.
- Criar, editar, excluir e curtir publicações.
- Mural com as publicações de todos.
- Buscar usuários, ver perfis, seguir e deixar de seguir.
- Editar os dados, trocar a senha e excluir a conta.

## Como funciona

```mermaid
flowchart LR
    N[Navegador] -->|cookie criptografado| W[dev-book-application-web]
    W -->|JWT| A[dev-book-api]
    A --> P[(PostgreSQL)]
```

- O token JWT fica em um cookie `HttpOnly` criptografado com `securecookie`. O JavaScript da página não tem acesso a ele.
- A página de perfil faz quatro chamadas à API ao mesmo tempo, com goroutines e channels: dados, seguidores, seguindo e publicações.

## Como executar

Pré-requisitos: Go e a [dev-book-api](https://github.com/LucasBarbosaRocha/dev-book-api) em execução.

```shell
cp example.env .env
go run main.go
```

Acesse http://localhost:5001. Com os dados de exemplo da API, entre com `usuario1@gmail.com` e senha `123456`.

| Variável | Uso |
|---|---|
| `API_URL` | Endereço da dev-book-api |
| `APP_PORT` | Porta desta aplicação |
| `HASH_KEY` | Autentica o cookie |
| `BLOCK_KEY` | Criptografa o cookie. Precisa ter 16, 24 ou 32 caracteres |

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `src/controllers` | Páginas e ações do usuário |
| `src/requisicoes` | Chamadas autenticadas à API |
| `src/cookies` | Gravação e leitura do cookie de sessão |
| `src/router` | Rotas e quais exigem login |
| `views` | Templates HTML |
| `assets` | CSS e JavaScript |

## Limitações conhecidas

- Não há testes automatizados.
- A API oferece um feed com as publicações de quem o usuário segue, mas nenhuma página o exibe.
- Os ícones e os avisos usam bibliotecas carregadas da internet.
