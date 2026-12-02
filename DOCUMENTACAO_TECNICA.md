# Documentação técnica do CRM NH Promotora

## Visão geral

O CRM atende promotores e administradores em consultas e propostas de antecipação do FGTS e crédito consignado CLT. Também mantém cadastro de clientes, acompanha propostas nas esteiras e distribui consultas em lote.

| Componente | Responsabilidade | Ponto de entrada |
| --- | --- | --- |
| Frontend | React 19, Vite 7, React Router e Axios. Telas de operação e administração. | [main.jsx](frontend/src/main.jsx), [App.jsx](frontend/src/App.jsx) |
| API | Node 20, Express 4, Sequelize 6, Zod e Axios. Login, regras de negócio, persistência e integração com parceiros. | [app.js](backend/src/app.js) |
| Worker FGTS | Python 3.11, Pika, pandas e requests. Consome lotes, lê CSV e chama a API Node por CPF. | [app.py](python_ms/app.py) |
| Infraestrutura | Nginx, MySQL 8, RabbitMQ 3 e Redis 7 em rede Docker. | [Compose padrão](docker-compose.yml), [Compose de produção](docker-compose.prod.yml) |

```text
Navegador → Nginx → Vite (:5173)
                  → /api/* → Express (:3000) → MySQL / Redis / parceiros

Express → RabbitMQ (consultas_lote) → worker Python → Express
   │                                      │
   └──────────── volume shared_uploads ────┘
```

O Nginx remove o prefixo `/api/` ao encaminhar a requisição. Por exemplo, o navegador usa `/api/auth/login` e o Express recebe `/auth/login`. A porta 3000 pertence à rede interna nos arquivos Compose versionados.

## Subir um ambiente de manutenção

Use Docker com Compose v2 e deixe as portas 82 e 3306 livres no loopback. Em um checkout novo, crie os arquivos de configuração a partir dos exemplos. A opção `-n` preserva os arquivos já existentes.

```bash
cp -n .env.example .env
cp -n backend/.env.example backend/.env
cp -n frontend/.env.example frontend/.env
cp -n python_ms/.env.example python_ms/.env
```

Preencha os valores vazios e substitua os marcadores pelas configurações e credenciais do ambiente. Mantenha os arquivos `.env` fora do Git.

| Local | Variáveis e finalidade |
| --- | --- |
| [.env.example](.env.example) → `.env` da raiz | `DB_ROOT_PASSWORD`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `REDIS_PASSWORD`. Interpoladas pelo Compose. |
| [backend/.env.example](backend/.env.example) → `backend/.env` | `DB_HOST` (no Compose, `mysql`), `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `REDIS_URL`, `RABBITMQ_URL`, `FRONTEND_URL`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `TOKEN_MS`, `TOKEN_AUTOMACAO_PYTHON`. `PORT` tem padrão 3000 e precisa corresponder ao upstream do Nginx. |
| [frontend/.env.example](frontend/.env.example) → `frontend/.env` | `VITE_API_URL`. Para acesso pelo Nginx na mesma origem, use `/api`. As variáveis `VITE_*` são públicas no navegador. |
| [python_ms/.env.example](python_ms/.env.example) → `python_ms/.env` | `rabbitMQ_host=rabbitmq`, `queue_name=consultas_lote`, `default_path_csvs=/app/csvs_consulta_lote`, `api_node_URL=http://node:3000` e `token_api_node` igual ao `TOKEN_MS`. Preserve maiúsculas e minúsculas nos nomes. |

Preencha `DB_NAME`, `DB_USER` e `DB_PASSWORD` com os mesmos valores na raiz e no backend. Use a mesma chave em `TOKEN_MS` no Node e `token_api_node` no worker.

Na rede Docker, as URLs do Node apontam para os serviços `redis` e `rabbitmq`. A `REDIS_URL` deve incluir a senha compatível com `REDIS_PASSWORD`. O worker cria a conexão Pika a partir do hostname, com os demais parâmetros de conexão padrão da biblioteca. Mantenha essa configuração coerente com a autenticação do broker.

Variáveis de integração lidas pelo backend:

| Parceiro | Variáveis |
| --- | --- |
| VCTex | `VCTex_baseURL`, `VCTEX_user`, `VCTEX_password` |
| Nossa Fintech | `NossaFintech_baseURL`, `NossaFintech_cpf`, `NossaFintech_password` |
| V8 | `v8_authURL`, `v8_baseURL`, `v8_username`, `v8_password`, `v8_audience`, `v8_client_id` |
| C6 | `C6_baseURL`, `C6_username`, `C6_password` |
| Lemit | `Lemit_baseURL`, `Lemit_API_key` |
| Nova Vida | `NV_baseURL`, `NV_usuario`, `NV_senha` |

O exemplo do backend também lista `FintechDoCorban_baseURL` e `FintechDoCorban_apiKey` para refletir a configuração local. Essas chaves podem ficar vazias, pois o código atual não as lê.

O Compose atual não injeta os arquivos de ambiente dos aplicativos via `env_file`. Os Dockerfiles usam `COPY . .`, e Node/Python carregam dotenv, enquanto Vite carrega seu ambiente. Os arquivos locais por componente correspondem a esse mecanismo no checkout padrão. Trate as imagens construídas com esses arquivos como sensíveis. Alterações em código ou nesses arquivos exigem rebuild do serviço nesse setup, pois os fontes não são montados no Compose versionado. O Node roda `npm start`; o frontend roda o servidor Vite inclusive no Compose de produção.

```bash
docker compose config --quiet
docker compose up -d --build
docker compose ps
docker compose logs --tail=100 nginx node python_ms mysql redis
```

Abra `http://127.0.0.1:82`. Se o navegador enviar um cabeçalho `Origin`, configure `FRONTEND_URL` com exatamente essa origem. A porta do MySQL no host é `127.0.0.1:3306`. Para parar mantendo os dados use `docker compose stop`. Para reiniciar um processo use `docker compose restart <serviço>`; para aplicar código na imagem use `docker compose up -d --build <serviço>`.

O Node abre a conexão Redis durante a carga dos módulos. O bootstrap chama `db.sync()`, inicia a conexão RabbitMQ, popula a tabela ISPB se vazia, chama as autenticações de VCTex, Nossa Fintech, V8 e C6 e então abre a porta HTTP. Depois dispara a primeira reconciliação das propostas para os parceiros com token disponível. Em banco vazio, combine previamente o provisionamento do primeiro admin com a equipe. O bootstrap versionado não cria usuário inicial e `POST /auth/registro` já exige admin.

## Onde alterar

- **API**. Siga `backend/src/routes/` → `controllers/` → `services/` → `repositories/` → `models/`. As rotas mostram os controles de acesso. Os controllers aplicam schemas de `middleware/ValidarBody*.js` e convertem `ZodError` e `HttpException` em respostas HTTP. Os adapters de parceiro em `services/integrations/` também fazem parte do mapeamento e da persistência em alguns fluxos.
- **Interface**. [routesConfig.jsx](frontend/src/config/routesConfig.jsx) define tela, permissão e visibilidade no menu. [PermissionRoute.jsx](frontend/src/routes/PermissionRoute.jsx) e [App.jsx](frontend/src/App.jsx) participam da navegação protegida. Os módulos moram em `frontend/src/modules/`, as telas administrativas de lotes em `pages/admin/` e os wrappers de FGTS e CLT em `services/`. [client.js](frontend/src/api/client.js) adiciona o JWT e limpa a sessão/redireciona para login em caso de 401.
- **Sessão**. `POST /auth/login` usa bcrypt e gera JWT com identidade e role. O frontend guarda usuário e token em `localStorage.auth_data`. A autorização da API vem de `AuthenticationToken` e, nas rotas administrativas, de `AuthorizeRoles('admin')`. As roles são `admin` e `promotor`. Ao alterar acesso, confira o middleware, os filtros por usuário no service/repository e o menu. Faça novo login após mudanças de role para testar com um token atualizado.
- **Integrações de serviço**. O worker usa o cabeçalho `apikey` com `TOKEN_MS` no grupo `/microservicos`. A automação externa de CLT usa outra chave, `TOKEN_AUTOMACAO_PYTHON`, no POST de `/consultasCLTPython`. Em ambos, chave ausente retorna 401 e chave inválida retorna 403.

## Rotas e fluxos de negócio

As rotas abaixo estão no formato recebido pelo Express. Para uso via Nginx, acrescente `/api`. O corpo, os campos aceitos e a validação vigente estão nos routers e schemas Zod. Há uma coleção em [.insomnia](.insomnia/) e uma referência de Postman no [README](readme.md). Confira os exemplos com o código antes de reutilizar requisições. Algumas listagens retornam 204 sem corpo quando não encontram registros.

| Área | Rotas e comportamento |
| --- | --- |
| Usuários | `POST /auth/login` é público. `POST /auth/registro` e gestão em `/usuarios` exigem admin. A troca de senha usa `PATCH /usuarios/:usuarioId/mudarSenha`. |
| Clientes | `GET /clientes` busca por CPF, `POST /clientes` cadastra, `POST /clientes/lemit` busca no CRM e consulta Lemit no fluxo de enriquecimento. `PATCH /clientes/:cpf/sincronizar-lemit` aplica limite via Redis de 100 chamadas por promotor a cada 24 horas, com exceção para admin. |
| FGTS manual | `GET/POST /consultas/FGTS/manual` lista/consulta. `ConsultasFGTSService` seleciona a integração pelo campo `instituicao` (`VCTex` ou `Nossa fintech`) e normaliza as anuidades. `PATCH /consultas/FGTS/marcarInelegivel` registra a inelegibilidade. |
| Propostas FGTS | `GET/POST /propostas/FGTS` lista/cria. Os PATCH em `/propostas/FGTS/cancelar` e `/propostas/FGTS/verificar` atuam na proposta. `GET /propostas/pesquisarBanco` consulta o catálogo bancário. |
| Consulta CLT | `POST /consultas/CLT/consultarVinculosMargemTabela` usa `v8` ou `Nossa fintech`. `POST /consultas/CLT/gerarAutorizacaoDataPrev` e `GET /consultas/CLT/bancarizadoras` usam Nossa Fintech. `POST /consultas/CLT/gerarLinkFormalizacao` usa `c6`. |
| Propostas CLT | `POST /propostas/CLT/simular`, `GET/POST /propostas/CLT` e `PATCH /propostas/CLT/cancelar`. `PropostasCLTService` direciona as operações para V8 ou Nossa Fintech. |
| Importação CLT | `POST /consultasCLTPython` recebe ofertas da automação externa; o service localiza/cria clientes e procura duplicatas por cliente, instituição e CNPJ. `GET /consultasCLTPython` lista via JWT, com filtro por promotor. `PATCH /consultasCLTPython/atribuir` exige admin. O worker Docker deste repositório consome o lote FGTS. |

Ao investigar valores ou situações divergentes na esteira, compare o contrato recebido do parceiro com o mapeamento no adapter e com a linha de proposta no MySQL. Os tokens de integração são mantidos em memória e há persistência em `token_apis` para reaproveitamento, conforme o adapter. [TaskScheduler.js](backend/src/utils/TaskScheduler.js) agenda renovação e acompanhamento em memória por processo. Reiniciar Node recria os timers no bootstrap. Múltiplas réplicas executariam seus próprios agendamentos.

### Lote FGTS passo a passo

1. Um admin envia `POST /consultas/FGTS/lote` em multipart com `file`, `id_promotor` e `instituicao`. [uploadCsv.js](backend/src/middleware/uploadCsv.js) grava o arquivo no volume compartilhado.
2. [ConsultasFGTSController.js](backend/src/controllers/ConsultasFGTSController.js) conta linhas e passa os metadados a [ConsultasLoteService.js](backend/src/services/ConsultasLoteService.js), que grava `consultas_lote` e publica na fila durável `consultas_lote`. A mensagem usa o ID do lote, IDs do admin e do promotor, nome do arquivo em `local_path` e instituição.
3. O [consumidor](python_ms/app/messaging/consumer.py) encaminha o job ao executor de uma thread. O [processador](python_ms/app/services/consulta_lote_service.py) lê CSV separado por ponto e vírgula, com exatamente as colunas `CPF`, `Cliente`, `Dt Nasc` e `Celular`. CPF é lido como texto. Se o cliente faltar, o worker tenta cadastrar com os dados da linha ou chama `/microservicos/clientes/novavida` para enriquecer. Apesar do nome da rota, o controller atual chama Lemit.
4. O worker chama `POST /microservicos/consulta/FGTS` para cada CPF, passando o lote e o promotor. Escreve CSVs de sucesso e erro nas subpastas `sucesso/` e `erro/` do volume. Atualiza o lote com `PATCH /microservicos/consultas_lote`. O estado inicial é `em_andamento`, cabeçalho inválido gera `cancelado` e o processamento até o fim gera `concluido`, mesmo que haja erros por CPF.
5. A página admin usa `GET /consultas/FGTS/lote`. O progresso compara registros de consulta associados no MySQL com o total contado na entrada. `PATCH /consultas/FGTS/lote/reatribuir` troca o promotor no lote e nas consultas vinculadas em duas operações de banco. Confira ambos em caso de falha parcial.

## Banco de dados e arquivos persistentes

| Tabela | O que contém |
| --- | --- |
| `usuarios` | Usuários e roles, com username único e senha armazenada como hash. |
| `clientes` | Cadastro central identificado por CPF único. |
| `cpfs_individuais` | Consultas/ofertas FGTS, vinculadas a cliente, usuário e, quando aplicável, lote por `id_consulta_lote`. |
| `consultas_lote` | Arquivo, instituição, admin, promotor, total e status do processamento FGTS. |
| `tabela_propostas`, `tabela_propostas_clt` | Propostas por produto, vinculadas a cliente e usuário. Incluem identificadores e status usados na reconciliação com os parceiros. |
| `consultasCLTPython` | Ofertas CLT importadas, vinculadas ao cliente e, após atribuição, ao usuário. |
| `token_apis`, `ISPB_consulta` | Tokens por integração e catálogo de instituições. |

O `db.sync()` é chamado sem `alter` ou `force`. Ele cria tabelas ausentes e não substitui uma migração de tabelas existentes. Não há pipeline de migrações versionado no checkout examinado. Para uma alteração de schema, planeje SQL de ida e compatibilidade com os registros existentes, valide em cópia de homologação e combine backup e reversão antes do deploy. O seed em [seedISPBs.js](backend/src/utils/seedISPBs.js) executa [ISPB_consulta.sql](backend/src/utils/ISPB_consulta.sql) só quando a tabela está vazia.

Os volumes `mysql_data`, `rabbitmq_data`, `redis_data` e `shared_uploads` guardam, respectivamente, banco, broker, Redis e CSVs de entrada/saída. Para restaurar lotes, considere em conjunto as linhas do MySQL e os arquivos do volume, além do estado da fila. Use IDs de lote e de proposta ao compartilhar diagnósticos. CPF, dados bancários, CSVs e tokens devem ficar nos canais restritos da equipe. Evite `docker compose down -v` em ambiente com dados a preservar.

## Deploy e retorno de versão

| Branch | Workflow | Script |
| --- | --- | --- |
| `homologacao` | Push dispara SSH com secrets do ambiente `homologacao`. | [deploy.dev.sh](deploy.dev.sh), usa `docker-compose.yml`. |
| `main` | Push dispara SSH com secrets do ambiente `producao`. | [deploy.prod.sh](deploy.prod.sh), usa `docker-compose.prod.yml`. |

O [workflow](.github/workflows/deploy.yml) entra no checkout da VPS. Cada script entra no diretório fixo do ambiente, executa Compose down, remove a pasta `nginx`, tenta remover o volume RabbitMQ, atualiza o checkout com `git reset --hard origin/<branch>` e sobe com rebuild. Alterações locais rastreadas na VPS podem ser descartadas. **Se a remoção do volume do RabbitMQ ocorrer, mensagens pendentes podem ser perdidas mesmo em fila durável.** Confira fila e lotes em andamento antes da janela de deploy. O script ignora falha na remoção do volume, então confirme o estado observado após a subida.

Na produção, o Nginx do Compose publica HTTP em `127.0.0.1:82` e HTTPS em `127.0.0.1:442`, com certificados de `newsale.tech` montados a partir de `/etc/letsencrypt`. O encaminhamento público até essas portas e a renovação de certificados precisam ser confirmados na VPS. Ao validar o deploy, confira o workflow, o status dos serviços, os logs de bootstrap e a navegação real.

Para voltar código em ambiente gerenciado pelo workflow, identifique o último deploy funcional e verifique se o banco ainda aceita aquela versão. Um revert na branch do ambiente aciona o fluxo normal de deploy, com o mesmo efeito sobre a fila. A reversão de código não restaura SQL, mensagens ou operações já enviadas aos parceiros.

## Diagnóstico de plantão

Use `docker compose -f docker-compose.prod.yml` no lugar de `docker compose` ao rodar os comandos no ambiente de produção.

| Sintoma | Onde conferir primeiro |
| --- | --- |
| Tela indisponível ou 502 | `docker compose ps` e logs de `nginx frontend node`. Se o Node reinicia, confira `REDIS_URL`, MySQL, seed e a última autenticação registrada no bootstrap. |
| Tela abre, mas a API falha no navegador | Confirme `VITE_API_URL`, prefixo `/api` e `FRONTEND_URL`. O callback CORS em `app.js` referencia `allowedOrigin` sem declaração quando a origem enviada diverge de `FRONTEND_URL`. Isso pode aparecer como erro de CORS ou falha do servidor. |
| API resp. 401 ou 403 | Verifique expiração do JWT, papel do usuário, cabeçalho correto e a correspondência entre a chave enviada e a variável da rota. O cliente redireciona para login em 401. |
| Lote em andamento sem progresso | Compare status e ID do lote, registros em `cpfs_individuais`, presença do CSV no volume, logs do Python e estado da fila. O Node espera o canal RabbitMQ em `getChannel()`, que hoje não define prazo máximo para essa espera. |
| Lote saiu da fila e não terminou | O worker confirma a mensagem no `finally` após submetê-la ao executor, antes de concluir o job. O callback também tenta um segundo ACK com nomes indefinidos (`ch` e `method`). Uma interrupção pode deixar trabalho parcial sem reentrega. Cruze banco, relatórios e arquivo de origem antes de reenviar. |
| Upload rejeitado ou 413 | Confira o limite do proxy. O dev configura `client_max_body_size 50M`; o arquivo de produção não declara esse ajuste. Para extensão inválida, o filtro de Multer referencia `db` em vez de chamar `cb` com o erro. Se ocorrer erro de diretório, confira o mount e a existência de `/app/csvs_consulta_lote`. |
| Esteira deixou de atualizar | Compare o status no parceiro, a linha no MySQL, a validade do token e os logs do timer. Em Nossa Fintech CLT, o reagendamento em `VerificarTodasAsPropostasCLT` aponta para `VerificarTodasAsPropostas` (FGTS). O bootstrap chama a função CLT uma vez quando o token está disponível. |
| Sincronização Lemit retorna 429 | Confira a role, o contador por promotor com prefixo `rl:lemit:` e os cabeçalhos de rate limit. Em reinício de Redis no ambiente padrão, confira o diretório de persistência efetivo: o Compose padrão monta `redis_data` em `/var/lib/redis/data`, e o de produção em `/data`. |

```bash
docker compose logs --tail=150 node python_ms nginx
docker compose exec rabbitmq rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers
docker compose exec python_ms ls -ld /app/csvs_consulta_lote /app/csvs_consulta_lote/sucesso /app/csvs_consulta_lote/erro
```

O RabbitMQ está configurado para escrever logs em `/var/log/rabbitmq/rabbit.log` dentro do container, com log de console desativado. Uma fila vazia, por si só, não confirma que os lotes terminaram. Antes de repetir criação de proposta após erro ou timeout, confira se o parceiro já recebeu a operação e se o CRM persistiu o identificador.

## Validação antes de publicar uma mudança

- Rode `npm ci`, `npm run lint` e `npm run build` em `frontend/` para alterações de interface. Há lockfiles no frontend e backend. O checkout examinado não apresenta uma suíte automatizada ou script de testes nos manifests.
- Em homologação, teste login de admin e promotor, navegação permitida e filtros de titularidade nas listagens afetadas. Confira que o fluxo pelo Nginx envia as requisições para a API esperada.
- Para alterações de parceiro, use conta e massa autorizadas de homologação. Valide o fluxo alterado da consulta à esteira, incluindo autorização, cancelamento e mudanças de status quando aplicáveis. Confira o registro local e o identificador remoto.
- Para alterações no worker, suba um CSV pequeno com dados autorizados, acompanhe fila, status e arquivos de saída. Confira também o retorno para cabeçalho inválido e o efeito de uma falha por CPF.
- Verifique a compatibilidade de schema com dados antigos, a persistência dos volumes envolvidos e os lotes em andamento antes da janela de deploy.

Este guia descreve o checkout versionado. A configuração efetiva das VPS, os acessos de plantão e a disponibilidade dos parceiros precisam ser conferidos no ambiente da equipe.
