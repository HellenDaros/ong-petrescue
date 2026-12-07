# Relatório de Segurança – I🧡PET (ong-petrescue)

Revisão somente leitura do backend Spring Boot, do frontend Next.js, do app JavaFX `ColdStartOng` e do histórico do git. Nenhum código foi alterado. A coluna *Confiança* é uma estimativa a partir da revisão. Nenhuma vulnerabilidade foi explorada na prática.

## Resumo

| # | Severidade | Arquivo | Linhas | Vulnerabilidade | Confiança |
|---|------------|---------|--------|-----------------|-----------|
| 1 | 🔴 CRÍTICA | `backend/src/main/resources/application.properties`, `UsuarioService.java`, `SecurityConfiguration.java`, `JWTFilter.java`, `ColdStartOng/.../UsuarioController.java` | 10; 196; 185; 89; 41 | Chave secreta hardcoded e pública protege o endpoint público `/usuarios/adm` (criação de ADMIN) e também assina os JWTs | 9/10 |
| 2 | 🔴 CRÍTICA | `AdotanteController.java`, `AdotanteService.java` | 21-25, 42-48; 66-73, 91-122 | IDOR em `/adotantes/{id}`: um adotante lê e altera dados de outro, incluindo e-mail e senha (tomada de conta) | 9/10 |
| 3 | 🟠 ALTA | `application.properties` (e histórico git, commit `db480cf`) | 4-5, 20 | Credenciais de banco hardcoded e versionadas, e senha antiga no histórico | 9/10 |
| 4 | 🟠 ALTA | `SecurityConfiguration.java`, `UsuarioService.java` | 203; 129-158, 226-244 | `FUNCIONARIO_ONG` pode alterar ou inativar o `ADMIN_ONG` (escalada de privilégio) | 8/10 |
| 5 | 🟡 MÉDIA | `application.properties` | 7-8 | `show-sql=true` e `ddl-auto=update` fixos, sem perfil de produção | 8/10 |
| 6 | 🟡 MÉDIA | `SecurityConfiguration.java`, `JWTFilter.java` | 191-195; 82, 90-91 | Swagger e `/v3/api-docs` públicos | 8/10 |
| 7 | 🟡 MÉDIA | `app/redux/slices/authSlice.ts`, `next.config.ts` | 20, 24-26 | JWT em cookie sem `HttpOnly` e sem `SameSite`, role confiada do cookie, sem CSP | 7/10 |
| 8 | 🟡 MÉDIA | `UsuarioService.java`, `AdotanteService.java`, `RecuperacaoSenhaService.java`, DTOs | 165; 37; 337 | Sem política de senha, sem `@Valid` nos DTOs e sem limite de tentativas de login | 8/10 |
| 9 | 🟡 MÉDIA | `FileStorageService.java` | 242-252 | Upload validado só pela extensão, sem checar o conteúdo real (magic bytes) | 6/10 |
| 10 | 🟡 MÉDIA | `TokenService.java` | 195-212 | Expiração do JWT com fuso fixo `-03:00`, tokens nunca removidos e sem logout | 7/10 |
| 11 | ⚪ BAIXA | `CorsConfiguration.java`, `app/services/api.ts` | 14; 6 | CORS e URL da API fixos em `localhost` | 8/10 |
| 12 | ⚪ BAIXA | `ColdStartOng/.../UsuarioController.java` | 38-43 | JSON montado por concatenação (injeção de campos) e uso de HTTP sem TLS | 7/10 |
| 13 | ⚪ BAIXA | `evento-form.tsx`, `empresa-form.tsx`, `EmailRepository.java`, `.idea/` | 218; 104; 40; – | `console.log(error)`, log do e-mail do destinatário e `.idea/` versionado | 6/10 |

---

## 🔴 Críticas

### 1. Chave secreta única, hardcoded e pública
- **Arquivos:**
  - `backend/src/main/resources/application.properties:10` (`spring.secretkey: gsfuhfidhsihf8547f6dsf`)
  - `ColdStartOng/src/main/java/com/example/coldstartong/UsuarioController.java:41` (a mesma chave dentro do código)
  - `backend/.../application/services/UsuarioService.java:196`
  - `backend/.../infra/config/SecurityConfiguration.java:185`
  - `backend/.../infra/config/JWTFilter.java:89`
- **O que acontece:**
  - O endpoint `POST /usuarios/adm` é público: está em `permitAll` e o filtro JWT o ignora.
  - A única proteção é comparar `secretKey` com o valor acima, que está no repositório (em dois lugares) e no histórico do git.
  - Qualquer pessoa que leia o repositório pode criar um usuário `ROLE_ADMIN` e, com ele, cadastrar ONGs em `/empresa`.
  - A mesma string é a chave HMAC que assina os JWTs. Quem a conhece pode forjar um token, embora hoje o token também precise existir na tabela `token`.
  - Uma chave que protege duas coisas diferentes faz com que o vazamento de uma comprometa as duas.
  - Não há limite de tentativas, então ela pode ser adivinhada por força bruta.
- **Correção recomendada:**
  - Trocar a chave e lê-la de variável de ambiente (`${JWT_SECRET}`) com pelo menos 32 bytes aleatórios.
  - Usar uma chave de provisionamento diferente da chave do JWT.
  - Remover ou proteger `/usuarios/adm`. Preferir um comando de linha de comando ou um seed executado uma única vez, e desabilitar o endpoint em produção.
  - Considerar a chave atual como comprometida e gerar outra.

### 2. IDOR em `/adotantes/{id}`: qualquer adotante pode tomar a conta de outro
- **Arquivos:**
  - `backend/.../presentation/AdotanteController.java:21-25` e `:42-48`
  - `backend/.../application/services/AdotanteService.java:66-73` e `:91-122`
  - `backend/.../infra/config/SecurityConfiguration.java:198` (`/adotantes/** → ROLE_ADOTANTE`)
- **O que acontece:**
  - O serviço busca o adotante só pelo `id` da URL e nunca confere se ele pertence ao usuário logado.
  - Um adotante logado pode chamar `GET /adotantes/{outroId}` e ler CPF, telefone e endereço de qualquer pessoa. Os ids são sequenciais, então é fácil enumerar.
  - `PUT /adotantes/{outroId}` com `email` e `senha` novos troca o e-mail e a senha da vítima. Isso é tomada de conta completa.
- **Correção recomendada:**
  - Obter o adotante a partir do `Authentication` e não do `id` da URL. O endpoint `/adotantelogado` já existe.
  - Ou comparar `adotante.getUsuario().getId()` com o usuário logado e devolver 403/404 se forem diferentes.
  - Exigir a senha atual para trocar e-mail ou senha.

---

## 🟠 Altas

### 3. Credenciais de banco hardcoded no repositório e no histórico
- **Arquivos:**
  - `backend/src/main/resources/application.properties:4-5` (`postgres` / `123456`)
  - Histórico do git: o commit `db480cf` contém a senha `Sen@c2023`.
  - `application.properties:20` expõe o e-mail da conta Gmail do projeto. A senha do e-mail já está corretamente em `${MAIL_PASSWORD:}`.
- **O que acontece:** senhas fracas ou antigas ficam publicadas. Se forem reaproveitadas em outros ambientes, o banco fica acessível a qualquer um. Apagar a linha depois não resolve, porque o histórico continua no GitHub.
- **Correção recomendada:**
  - Usar `${DB_PASSWORD}` e demais variáveis de ambiente, com um `application-dev.properties` fora do versionamento.
  - Trocar as senhas que já foram publicadas.
  - Adicionar `application-*.properties` e `.env*` ao `backend/.gitignore`. Hoje só o `.gitignore` da raiz ignora `.env*`.
  - Se o repositório for público, usar `git filter-repo` ou BFG, ou assumir que os segredos já vazaram.

### 4. Escalada de privilégio dentro da ONG
- **Arquivos:**
  - `backend/.../infra/config/SecurityConfiguration.java:203`
  - `backend/.../application/services/UsuarioService.java:129-158` (`AterarUsuario`) e `:226-244` (`AlterarStatus`)
- **O que acontece:**
  - `PUT /usuarios/{id}` aceita `ADMIN_ONG` e `FUNCIONARIO_ONG` e só filtra pela empresa.
  - Um funcionário pode trocar o e-mail e a senha do administrador da ONG e assumir a conta dele.
  - `AlterarStatus` só protege `ROLE_ADMIN`. Um funcionário consegue inativar o `ROLE_ADMIN_ONG`.
- **Correção recomendada:**
  - Separar as permissões: só `ADMIN_ONG` pode criar, editar ou inativar usuários, e um funcionário só edita o próprio perfil.
  - Bloquear a alteração de usuários com role maior ou igual à do usuário logado.
  - Exigir a senha atual para trocar senha ou e-mail.

---

## 🟡 Médias

### 5. `show-sql` e `ddl-auto` fixos no arquivo principal
- **Arquivo:** `application.properties:7-8`
- **O que acontece:** em produção, os SQLs vão para o log. O `update` altera o schema automaticamente e pode causar mudanças perigosas ou perda de dados.
- **Correção recomendada:** mover essas opções para um perfil `dev`. Em produção, usar `ddl-auto=validate` com Flyway ou Liquibase e `show-sql=false`.

### 6. Swagger e `/v3/api-docs` públicos
- **Arquivos:** `SecurityConfiguration.java:191-195`, `JWTFilter.java:82,90-91`
- **O que acontece:** a documentação completa da API fica aberta para qualquer pessoa. Isso facilita o reconhecimento do sistema, inclusive do endpoint `/usuarios/adm`.
- **Correção recomendada:** desativar o Swagger em produção (`springdoc.api-docs.enabled=false`) ou exigir autenticação.

### 7. Token JWT e dados do usuário em cookies sem `HttpOnly` e sem `SameSite`
- **Arquivos:** `app/redux/slices/authSlice.ts:20` e `:24-26`, `next.config.ts`
- **O que acontece:**
  - O token vai para um cookie criado por JavaScript (`js-cookie`), portanto legível por JS. Qualquer XSS futuro rouba a sessão.
  - O cookie `usuario` (com a role) não tem `secure` e é lido com `JSON.parse` sem validação.
  - A role guardada no cookie serve só para a interface. Um usuário pode editá-la e ver telas que não deveria, mas o backend continua protegendo a API.
- **Pontos positivos:** o React escapa o conteúdo por padrão e não há `dangerouslySetInnerHTML`. O risco de XSS hoje é baixo.
- **Correção recomendada:**
  - Fazer o backend emitir o token em cookie `HttpOnly; Secure; SameSite=Lax`. Como o CSRF está desabilitado, avaliar essa mudança em conjunto.
  - Alternativamente, guardar o token só em memória e usar *refresh token*.
  - Não confiar no `usuario` do cookie. Buscar os dados em `/usuarios/usuariologado`.
  - Adicionar cabeçalhos de segurança (CSP) em `next.config.ts`, que hoje está vazio.

### 8. Sem política de senha nem validação de entrada
- **Arquivos:** `UsuarioService.java:165`, `AdotanteService.java:37`, `RecuperacaoSenhaService.java:337` e todos os DTOs (`UsuarioRequest`, `AdotanteRequest`, etc.)
- **O que acontece:**
  - A senha só precisa ser "não vazia", então "1" é aceito. Não há `@Valid`, `@Email`, `@Size` nem `@NotBlank` nos DTOs.
  - Também não há limite de tentativas em `/auth/login` nem em `/usuarios/adm`.
- **Correção recomendada:** adicionar `spring-boot-starter-validation` com `@Valid` nos controllers, exigir no mínimo 8 caracteres e usar um limite de tentativas (Bucket4j ou similar).

### 9. Upload de imagem validado só pela extensão
- **Arquivo:** `backend/.../application/services/FileStorageService.java:242-252`
- **O que acontece:**
  - Há controles bons: lista de extensões, nome gerado com UUID, limite de 5 MB e a pasta `uploads/` no `.gitignore`.
  - Mas não se verifica o conteúdo real do arquivo (*magic bytes*) nem o `Content-Type`. Um arquivo qualquer renomeado para `.png` é aceito e servido publicamente em `/uploads/**`.
  - Não foi possível confirmar que isso leve a execução de código, por isso a severidade é média.
- **Correção recomendada:** validar o conteúdo com `ImageIO.read()` ou checar os magic bytes, e adicionar o cabeçalho `X-Content-Type-Options: nosniff`.

### 10. JWT: expiração com fuso fixo e tokens nunca removidos
- **Arquivo:** `TokenService.java:195-212`
- **O que acontece:**
  - `LocalDateTime.now().toInstant(ZoneOffset.of("-03:00"))` só está correto se o servidor estiver em UTC-3. Num servidor em UTC, o token vale 3 horas a mais que o configurado.
  - Os tokens ficam na tabela `token` sem limpeza e não há endpoint de logout para revogá-los.
  - Ponto bom: o token precisa estar no banco, e a troca de senha apaga os tokens do usuário.
- **Correção recomendada:** usar `Instant.now().plus(Duration.ofMinutes(...))`, criar um endpoint de logout e uma rotina que apague os tokens expirados.

---

## ⚪ Baixas

- **CORS fixo em `http://localhost:3000`** (`CorsConfiguration.java:14`). É seguro em desenvolvimento, mas em produção a origem deve vir de uma propriedade. O mesmo vale para `baseURL: "http://localhost:8080"` em `app/services/api.ts:6`, que deveria usar `NEXT_PUBLIC_API_URL`, com HTTPS em produção.
- **App JavaFX monta JSON por concatenação** (`ColdStartOng/.../UsuarioController.java:38-43`). Aspas no nome ou no e-mail quebram ou injetam campos no JSON. Usar Jackson ou Gson. Ele também usa `http://` sem TLS.
- **`console.log(error)` no frontend** (`evento-form.tsx:218`, `empresa-form.tsx:104`). Pode mostrar detalhes da resposta no navegador. Remover nas versões finais.
- **Log com e-mail do destinatário** (`EmailRepository.java:40`). É só o e-mail, não a senha nem o token, então o risco é baixo.
- **`.idea/` versionado** (`.idea/workspace.xml` e `ColdStartOng/.idea/`). Não foram encontrados segredos, mas é bom ignorar a pasta no `.gitignore` da raiz.
- **Sem Docker, docker-compose nem `.env` commitado.** Nada a reportar. Ao criar um Dockerfile, não rodar como root e não copiar `application.properties` com segredos.

---

## ✅ Pontos positivos

- As senhas usam **BCrypt** (`BCryptPasswordEncoder`).
- O fluxo de **"esqueci a senha"** está bem feito:
  - token aleatório com `SecureRandom` de 256 bits;
  - só o hash SHA-256 é guardado no banco;
  - o token expira e é de uso único;
  - a resposta é a mesma exista ou não o e-mail (sem enumeração de contas);
  - há um intervalo entre pedidos;
  - os tokens de sessão são invalidados ao trocar a senha;
  - o e-mail escapa o HTML com `HtmlUtils.htmlEscape`.
- **Sem SQL injection:** só uso de Spring Data e `Specification`/Criteria (parâmetros ligados), sem concatenar SQL.
- Os dados são **separados por empresa** (`findByIdAndEmpresa_Id`) na maior parte dos serviços (animais, eventos, termos, adoções).
- A autorização por role em `SecurityConfiguration` tem `anyRequest().authenticated()` como regra padrão.
- O `GlobalExceptionHandler` devolve mensagens genéricas, sem stack trace.
- O login devolve a mesma mensagem para e-mail ou senha errados.
- A consulta ao ViaCEP usa host fixo e o CEP sanitizado (somente dígitos), então não há SSRF.
- Os segredos de e-mail usam variável de ambiente, e o `.gitignore` da raiz ignora `.env*`.
- As dependências são recentes (Spring Boot 4.0.4, Next 16.1.6, axios 1.13).

---

## 📋 Prioridade de correção

1. Trocar e revogar o segredo `gsfuhfidhsihf8547f6dsf`, movê-lo para variável de ambiente e **fechar ou proteger `/usuarios/adm`** (itens 1 e 3).
2. **Corrigir o IDOR em `/adotantes/{id}`**, usando o usuário logado em vez do `id` da URL (item 2).
3. Restringir a edição e a inativação de usuários ao `ADMIN_ONG` e impedir alterar quem tem role maior (item 4).
4. Remover as credenciais do banco do repositório, rotacionar as senhas e ignorar `application-*.properties` (item 3).
5. Colocar `ddl-auto`, `show-sql` e o Swagger em perfil de desenvolvimento (itens 5 e 6).
6. Adicionar validação de entrada (`@Valid`), política de senha e limite de tentativas de login (item 8).
7. Melhorar o armazenamento do token no frontend (cookie `HttpOnly`) e adicionar cabeçalhos de segurança/CSP (item 7).
8. Validar o conteúdo real dos uploads e corrigir o cálculo de expiração do JWT, com logout (itens 9 e 10).
9. Itens de baixo risco: CORS e URLs por ambiente, JSON no app JavaFX, `console.log`, `.idea/`.
