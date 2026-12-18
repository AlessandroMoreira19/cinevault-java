<div align="center">
  <h1>CineVault Java</h1>

  <p>
    Aplicação desktop para catalogação, busca e interação com conteúdos multimídia (filmes, séries e músicas), estruturada em <strong>Java Swing</strong> com arquitetura <strong>MVC</strong> e persistência relacional em <strong>PostgreSQL</strong>.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Java-JDK_25-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
    <img src="https://img.shields.io/badge/UI-Java_Swing-007396?style=flat-square" alt="Java Swing" />
    <img src="https://img.shields.io/badge/PostgreSQL-42.7-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
    <img src="https://img.shields.io/badge/Maven-Build-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Apache Maven" />
    <img src="https://img.shields.io/badge/Arquitetura-MVC_%2B_DAO-10B981?style=flat-square" alt="MVC + DAO" />
  </p>
</div>

---

## Sobre o Projeto

O **CineVault Java** é um sistema desktop voltado à organização centralizada de catálogos de entretenimento — reunindo filmes, séries e álbuns musicais em uma única interface gráfica responsiva com estado persistente por usuário.

O sistema combina autenticação individual, busca incremental por título, filtragem por categoria, sistema de reações (*curtir/descurtir*) com lógica de alternância (*toggle*) e gerenciamento de biblioteca pessoal de favoritos, apoiado por integridade referencial no **PostgreSQL** via **JDBC**.

▶️ **Demonstração em vídeo:** [Assistir no YouTube](https://youtu.be/c6tYy0Z3pRQ)

---

## Funcionalidades Principais

- **Catálogo multimídia unificado:** listagem e filtragem dinâmica entre filmes, séries e músicas com exibição de metadados específicos por tipo (diretor, duração, temporadas, artista, álbum, gênero, ano e classificação).
- **Painel lateral adaptativo em Java Swing:** carregamento dinâmico de capas (`capas/` e coluna binária no banco) e detalhes do item selecionado com atualização fluida da interface (`revalidate()` / `repaint()`).
- **Busca incremental por título:** pesquisa case-insensitive (`ILIKE`) ordenada por categoria e título diretamente no PostgreSQL.
- **Autenticação e sessão de usuário:** fluxo dedicado de criação de conta (`JFrameCriarConta`) e login (`JFrameLogin`), mantendo o identificador do usuário ativo em memória (`Sessao`) para isolar interações por perfil.
- **Sistema de Toggle para reações e favoritos:** marcação e desmarcação atômica de curtidas (`1`), descurtidas (`-1`) ou estado neutro (`0`), além de lista independente de conteúdos favoritos por usuário.

---

## Arquitetura & Decisões Técnicas

- **Padrão MVC + Camada DAO:**
  - **Model (`fei.model` e `fei.model.dao`):** entidades de domínio (`Midia`, `Usuario`, `Sessao`) e classes de persistência (`MidiaDao`, `UsuarioDao`, `Conexao`) isolando todo o SQL da camada visual.
  - **View (`fei.view`):** janelas em Java Swing (`JFrameMenu`, `JFrameLogin`, `JFrameCriarConta`, `JFrameMidia`) focadas em eventos visuais e feedback imediato de estado.
  - **Controller (`fei.controller.Controller`):** orquestração entre eventos da interface, regras de sessão, alternância de reações/favoritos e chamadas aos DAOs.
- **Upsert atômico e integridade no PostgreSQL:** uso de `PreparedStatement` contra SQL Injection, cláusula `ON CONFLICT (id_usuario, id_midia) DO UPDATE` para atualização idempotente de reações e chaves estrangeiras com restrições de domínio (`CHECK`).
- **Credenciais externalizadas com `dotenv-java`:** a classe `Conexao` carrega a senha do banco a partir de arquivo `.env` local sem expor segredos no código-fonte.

---

## Stack Tecnológica

| Camada | Tecnologia / Dependência (`pom.xml`) |
| :--- | :--- |
| **Linguagem & Build** | Java (`maven.compiler.release` 25), Apache Maven |
| **Interface Desktop** | Java Swing (`javax.swing`, `java.awt`), `org.netbeans.external:AbsoluteLayout:RELEASE290` |
| **Banco de Dados** | PostgreSQL, Driver JDBC `org.postgresql:postgresql:42.7.10` |
| **Configuração** | `io.github.cdimascio:dotenv-java:3.2.0` |

### Modelo Relacional (PostgreSQL)

| Tabela | Colunas Utilizadas pelos DAOs | Papel no Sistema |
| :--- | :--- | :--- |
| `usuarios` | `id`, `usuario`, `senha` | Credenciais e identificação única de cada conta |
| `catalogo` | `id`, `tipo`, `titulo`, `genero`, `duracao`, `temporadas`, `ano`, `album`, `artista`, `diretor`, `classificacao`, `capa` | Catálogo central de filmes, séries e músicas |
| `reacoes` | `id_usuario`, `id_midia`, `valor` (`1`, `-1`, `0`) | Registro de curtidas e descurtidas com chave única `(id_usuario, id_midia)` |
| `favoritos` | `id_usuario`, `id_midia` | Relacionamento N:N da lista pessoal de favoritos |

---

## Estrutura do Projeto

```text
cinevault-java/
├── pom.xml                                     # Configuração Maven e dependências (PostgreSQL JDBC, dotenv-java)
├── Diagrama.png                                # Diagrama arquitetural do sistema
├── capas/                                      # Acervo local de capas de filmes, séries e álbuns
└── src/main/java/fei/
    ├── feitv/
    │   └── Main.java                           # Ponto de entrada da aplicação desktop
    ├── controller/
    │   └── Controller.java                     # Coordenação de fluxos, filtros, sessão e toggles
    ├── model/
    │   ├── Midia.java                          # Entidade de mídia do catálogo
    │   ├── Usuario.java                        # Entidade de usuário
    │   ├── Sessao.java                         # Controle do usuário autenticado na sessão ativa
    │   └── dao/
    │       ├── Conexao.java                    # Conexão JDBC PostgreSQL via dotenv-java
    │       ├── MidiaDao.java                   # Consultas de catálogo, busca ILIKE, reações e favoritos
    │       └── UsuarioDao.java                 # Cadastro e autenticação de usuários
    └── view/
        ├── JFrameMenu.java                     # Tela inicial de acesso
        ├── JFrameLogin.java                    # Interface de autenticação
        ├── JFrameCriarConta.java               # Interface de cadastro
        └── JFrameMidia.java                    # Catálogo principal, filtros e painel lateral adaptativo
```

---

## Como Executar Localmente

### Pré-requisitos
- **Java JDK 25** (ou ajuste `<maven.compiler.release>` no `pom.xml` para o seu JDK 17/21 local)
- **Apache Maven** 3.8+ (ou IDE com suporte Maven integrado, como NetBeans, IntelliJ IDEA ou Eclipse)
- **PostgreSQL** em execução local na porta `5432`

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/AlessandroMoreira19/cinevault-java.git
   cd cinevault-java
   ```

2. **Prepare as tabelas no PostgreSQL:**
   Por padrão, `Conexao.java` conecta em `jdbc:postgresql://localhost:5432/postgres` com o usuário `postgres`. Garanta que as tabelas abaixo existam no esquema público:
   ```sql
   CREATE TABLE IF NOT EXISTS usuarios (
     id SERIAL PRIMARY KEY,
     usuario VARCHAR(100) UNIQUE NOT NULL,
     senha VARCHAR(255) NOT NULL
   );

   CREATE TABLE IF NOT EXISTS catalogo (
     id SERIAL PRIMARY KEY,
     tipo VARCHAR(30) NOT NULL,
     titulo VARCHAR(255) NOT NULL,
     genero VARCHAR(100),
     duracao VARCHAR(50),
     temporadas VARCHAR(50),
     ano VARCHAR(10),
     album VARCHAR(150),
     artista VARCHAR(150),
     diretor VARCHAR(150),
     classificacao VARCHAR(30),
     capa BYTEA
   );

   CREATE TABLE IF NOT EXISTS reacoes (
     id_usuario INTEGER NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,
     id_midia INTEGER NOT NULL REFERENCES catalogo(id) ON DELETE CASCADE,
     valor SMALLINT NOT NULL CHECK (valor IN (-1, 0, 1)),
     PRIMARY KEY (id_usuario, id_midia)
   );

   CREATE TABLE IF NOT EXISTS favoritos (
     id_usuario INTEGER NOT NULL REFERENCES usuarios(id) ON DELETE CASCADE,
     id_midia INTEGER NOT NULL REFERENCES catalogo(id) ON DELETE CASCADE,
     PRIMARY KEY (id_usuario, id_midia)
   );
   ```

3. **Configure o arquivo `.env` na raiz do projeto:**
   Crie um arquivo `.env` contendo a senha do seu usuário `postgres` local (utilizando exatamente o nome da chave lida em `Conexao.java`):
   ```env
   SEHNA_DB=sua_senha_do_postgresql
   ```

4. **Compile e execute a aplicação:**
   Via Maven no terminal:
   ```bash
   mvn compile exec:java -Dexec.mainClass="fei.feitv.Main"
   ```
   Ou abra o projeto na sua IDE Java e execute diretamente a classe `fei.feitv.Main`.

---

## Autor

Desenvolvido por **Alessandro Moreira**

- **Portfólio:** [alessandromoreira19.vercel.app](https://alessandromoreira19.vercel.app)
- **Página do Projeto:** [alessandromoreira19.vercel.app/projetos/cinevault-java](https://alessandromoreira19.vercel.app/projetos/cinevault-java)
- **GitHub:** [@AlessandroMoreira19](https://github.com/AlessandroMoreira19)
