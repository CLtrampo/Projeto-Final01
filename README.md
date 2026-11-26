# Sistema de Organização de Recursos

Aplicação desenvolvida em *Java com Spring Boot* para facilitar a gestão e a alocação de recursos organizacionais, otimizando o acompanhamento de pedidos e o fluxo de trabalho.

---

## Tecnologias

* **Linguagem:** Java 21+
* **Framework:** Spring Boot 3.5.7
* **Gerenciamento de Dependências:** Maven
* **Banco de dados:** PostgreSQL
* **Qualidade de Código:** SonarCloud / SonarQube
* **Testes:** JUnit 5, Testcontainers e WireMock
* **Controle de Versão:** Git & GitHub

---

## Estrutura do Projeto

* `src/main/java` — Código-fonte da aplicação (Controllers, Services, Repositories, entidades e configurações)
* `src/main/resources` — Configurações do projeto e arquivos de propriedades
* `src/test/java` — Testes automatizados de integração
* `docs/` — Documentação técnica, requisitos, diagramas e evidências
* `.github/` — Automações e pipelines de integração contínua (CI/CD)

---

## Integrante

* **Cristhopher** — Desenvolvimento, documentação, configuração, testes e revisão do projeto.

---

## Pré-requisitos

* JDK 21 ou superior
* Docker em execução para os testes de integração com Testcontainers
* PostgreSQL local para executar a aplicação com o perfil `dev`
* Git

## Como obter o projeto

```bash
git clone https://github.com/CLtrampo/Projeto-Organiza-o-de-Recursos01
cd Projeto-Organiza-o-de-Recursos01
```

## Como executar os testes

O projeto inclui Maven Wrapper. No Linux/macOS:

```bash
./mvnw -B clean verify
```

No Windows:

```powershell
.\mvnw.cmd -B clean verify
```

Os testes de integração usam PostgreSQL por meio do Testcontainers e simulam a API externa de notificação com WireMock. Portanto, o Docker precisa estar iniciado.

O JaCoCo gera os relatórios em `target/site/jacoco/` e verifica os limites configurados no `pom.xml` (80% de cobertura de linhas e 70% de branches).

## Como executar a aplicação

Configure um banco PostgreSQL local chamado `organizacao_recursos`, com usuário e senha conforme `src/main/resources/application.yml` (perfil `dev`), e execute:

Linux/macOS:

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Windows:

```powershell
.\mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=dev
```

A aplicação utiliza a porta padrão `8080`. A integração de notificações está configurada para `http://localhost:8089`; para uso real, configure o serviço externo correspondente.

## Qualidade e SonarCloud

O arquivo `sonar-project.properties` utiliza:

* Projeto: `Cristhopher_organizacao-recursos`
* Organização: `cristhopher`
* Plataforma: `https://sonarcloud.io`

A análise SonarCloud exige que o projeto esteja disponível na organização configurada e que o token de acesso seja informado de forma segura no ambiente, sem armazená-lo no repositório.
