# Dabar

Aplicativo Android em **Java** para guardar resumos em áudio, organizados por categoria. O usuário também cria metas e recebe um lembrete diário.

## Funcionalidades

- Cadastro e login
- Gravar, ouvir e apagar resumos em áudio
- Organizar os resumos por categoria
- Criar e editar metas
- Lembrete diário por notificação
- Citação do dia, buscada em uma API externa

## Tecnologias

| Uso | Tecnologia |
|---|---|
| Linguagem | Java 11 |
| Banco local | Room, com DAO, chave estrangeira e exclusão em cascata |
| Login e metas | Firebase Authentication e Cloud Firestore |
| API externa | Retrofit e Gson |
| Atualização da tela | LiveData |

## Onde olhar no código

- [`Resumo`](app/src/main/java/br/edu/ifsuldeminas/mch/dabar/Resumo.java) e [`Categoria`](app/src/main/java/br/edu/ifsuldeminas/mch/dabar/Categoria.java): entidades e relacionamento
- [`ResumoDAO`](app/src/main/java/br/edu/ifsuldeminas/mch/dabar/ResumoDAO.java) e [`CategoriaDAO`](app/src/main/java/br/edu/ifsuldeminas/mch/dabar/CategoriaDAO.java): acesso ao banco
- [`NovaMetaActivity`](app/src/main/java/br/edu/ifsuldeminas/mch/dabar/NovaMetaActivity.java): criação e edição de metas no Firestore

## Como rodar

1. Abra a pasta no Android Studio.
2. Espere o Gradle baixar as dependências.
3. Rode em um aparelho ou emulador com Android 11 (API 30) ou mais recente.

## Limitações

Projeto da graduação, de 2025, sem manutenção ativa.

- As consultas do Room rodam na thread principal. O correto é usar uma thread separada.
- A chamada da API de citações não valida o certificado HTTPS. Isso precisa ser corrigido antes de qualquer uso real.

## Equipe

Pedro Bitencourt, Luís Gustavo Teodoro da Silva, Enrique Rocha Lobo da Silva e João Henrique.

**Minha parte:** a base do acesso a dados (categorias, resumos e DAOs), o CRUD de metas, o lembrete por notificação e a navegação entre as telas.
