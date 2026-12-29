# 1. Categoria: Operacional

A categoria **Operacional** reúne as rotinas do dia a dia: acompanhamento de métricas, abertura de solicitações de eventos/equipamentos/locais, separação, entrega, devolução, leitura de QR Code e consulta à agenda.

---

## Visão Geral dos Itens do Menu

| Item no menu | Rota | Perfis exibidos | Restrição efetiva na rota/API |
|---|---|---|---|
| **Dashboard Geral** | `/admin/dashboard` | `ADMIN`, `ESTOQUISTA` | Apenas `ADMIN` (veja [observação técnica](./04-acesso-e-suporte.md#pontos-de-atenção-técnicos)) |
| **Solicitações** | `/` | `ADMIN`, `ESTOQUISTA`, `SETOR` | Todos autenticados |
| **Meus Pedidos** | `/meus-pedidos` | `SETOR` | `SETOR` (rota aceita também `ADMIN`/`ESTOQUISTA`) |
| **Entregas & Devoluções** | `/entregas` | `ADMIN`, `ESTOQUISTA` | `ADMIN`, `ESTOQUISTA` |
| **Scanner QR** | `/scanner` | `ADMIN`, `ESTOQUISTA` | `ADMIN`, `ESTOQUISTA` |
| **Agenda Pública** | `/agenda` | Todos | Público (acessível também sem login) |

---

## 1.1 Dashboard Geral (`/admin/dashboard`)

Painel executivo para acompanhar a situação instantânea do estoque e devoluções pendentes.

### Indicadores (KPIs)
- **Total Acervo:** quantidade total de equipamentos cadastrados.
- **Em Uso (Emprestados):** itens com status `EMPRESTADO`.
- **Com Avaria:** itens em `COM_DEFEITO`, `EM_MANUTENCAO` ou com avaria em aberto (`resolvido = false`).
- **Total de Requisições:** volume total registrado.

### Gráficos e Tabelas
- **Status do Acervo** (gráfico de rosca): proporção entre *Disponível*, *Emprestado* e *Com Defeito*.
- **Top Setores Solicitantes** (gráfico de barras): até 5 departamentos com maior número de requisições.
- **Requisições Pendentes de Devolução:** lista setores com itens em aberto (`EMPRESTADO`, `AGUARDANDO_DEVOLUCAO`, `AGUARDANDO_ACEITE`), destacando automaticamente registros cuja data de término do evento já passou com a etiqueta **`Atrasado`**.

### Atalhos rápidos
- **Novo Equipamento** → `/admin/equipamentos`
- **Nova Requisição** → `/`

---

## 1.2 Solicitações (`/`)

Calendário mensal interativo que centraliza o agendamento de eventos, reserva de espaços físicos e pedido de equipamentos.

### Como navegar no calendário
- Use as setas **`<`** e **`>`** para trocar o mês ou clique em **`Hoje`** para retornar ao mês atual.
- Cada evento aparece no dia correspondente colorido pela **cor personalizada do usuário** (quando definida) ou pelo **status** da solicitação.
- Clique em um evento existente para abrir o modal **Detalhes do Evento** (solicitante, departamento, período, local e lista de equipamentos).

### Como criar uma nova solicitação
1. Clique em **`Solicitar Evento`** ou clique diretamente em um dia no calendário.
2. **Para quem é esta solicitação?** *(exibido apenas para `ADMIN` e `ESTOQUISTA`)*:
   - **Para mim mesmo** (`SELF`);
   - **Departamento / Evento Externo (Sem Login)** (`EXTERNAL`): informe *Nome do Responsável / Evento*, *Departamento Associado* e *WhatsApp (opcional)*;
   - **Usuário Cadastrado:** selecione um usuário ou solicitante avulso da lista (o WhatsApp é preenchido automaticamente se cadastrado).
3. **Horários do Evento:**
   - **Montagem (Opcional):** data e hora para preparação do espaço;
   - **Início do Evento (obrigatório);**
   - **Término do Evento (obrigatório).**
4. **Local do Evento (Opcional):** escolha *Não reservar / Outro local* ou clique no card de um espaço físico. Se já existir reserva/evento no período, o card exibe o aviso **`Ocupado <horários>`**.
5. **Equipamentos:**
   - Filtre por categoria (usuários `SETOR` veem apenas categorias autorizadas ao seu perfil).
   - Itens com defeito não entram na seleção.
   - Itens do mesmo nome são agrupados em cards; ajuste a quantidade desejada com **`-`** e **`+`**.
   - Se parte ou todo o lote estiver alocado no período, o card exibe o aviso **`X em uso`** ou **`Esgotado`**.
6. **Material Necessário Adicional:** campo livre para observações (ex.: cadeiras, mesas, água, cabos extras).
7. Clique em **`Confirmar Solicitação`**.

> Se houver conflito ou alerta retornado pelo servidor, o sistema exibe o aviso em notificação na tela.

---

## 1.3 Meus Pedidos (`/meus-pedidos`)

Visão do solicitante (**`SETOR`**) para acompanhar suas próprias requisições e reservas de locais.

### Abas disponíveis
- **Em Análise:** `PENDENTE` e `AGUARDANDO`
- **Aprovados:** `AGUARDANDO_SEPARACAO`, `EM_SEPARACAO` e `CONFIRMADA`
- **Em Andamento:** `EMPRESTADO`, `AGUARDANDO_DEVOLUCAO` e `AGUARDANDO_ACEITE`
- **Finalizados:** `DEVOLVIDO`, `CANCELADO`, `CANCELADA`, `RECUSADO`, `RECUSADA`

### Ações do solicitante
- **`Ver`:** abre os detalhes completos da solicitação (ID, local, equipamentos e status).
- **`Recebido`:** aparece quando o pedido está em `AGUARDANDO_ACEITE` ou `AGUARDANDO_DEVOLUCAO`, confirmando o recebimento (`POST /requisicoes/:id/receber`).
- **`Cancelar`:** disponível apenas para requisições próprias ainda em `PENDENTE` ou `AGUARDANDO_SEPARACAO`.

---

## 1.4 Entregas & Devoluções (`/entregas`)

Central operacional do **`ADMIN`** e **`ESTOQUISTA`** para gerenciar separação, entrega, devolução e empréstimos rápidos.

### Botões de ação rápida no topo
- **`Liberar` (Empréstimo Rápido):** abre um modal para escolher um usuário cadastrado ou cadastrar/informar um **Solicitante Avulso / Externo** (nome, departamento, WhatsApp opcional). Cria uma requisição na hora e abre o scanner para bipar os itens entregues.
- **`Devolver`:** abre o scanner diretamente em modo **Devolução Global** (`DEVOLUCAO_GLOBAL`) — ao bipar qualquer equipamento emprestado, o sistema localiza automaticamente a requisição ativa dele.

### Abas operacionais
- **Aguardando:** pedidos em `PENDENTE` / `AGUARDANDO`
- **Para Separar:** `AGUARDANDO_SEPARACAO` / `EM_SEPARACAO` / `CONFIRMADA`
- **Emprestados:** `EMPRESTADO` / `AGUARDANDO_ACEITE`
- **Para Devolver:** `AGUARDANDO_DEVOLUCAO`

Na versão instalada do Painel FAP, os registros podem ser visualizados e filtrados **agrupados por solicitante** e por tipo (materiais / reserva de espaço).

### Ações por pedido
- **`Ver`:** exibe detalhes completos do pedido.
- **`Bipar`:** abre o **Scanner QR** já vinculado ao ID da requisição para conferência item a item.
- **`Entregar`:** marca a entrega manualmente sem uso do scanner (`POST /requisicoes/:id/entregar-manualmente`).
- **`Receber`:** confirma a devolução manual de um pedido `EMPRESTADO` sem bipar (`POST /requisicoes/:id/devolver-manualmente`), retornando os itens para `DISPONIVEL`.
- **`Cancelar`:** cancela o pedido, cancela eventual reserva de local vinculada e devolve equipamentos reservados/emprestados para `DISPONIVEL`.
- **Confirmar Local** *(API `/requisicoes/:id/confirmar-local`)*: confirma a reserva do espaço físico e dispara mensagem automática no WhatsApp quando cadastrado.

---

## 1.5 Scanner QR (`/scanner`)

Leitor de QR Code via câmera para conferência de **saída (entrega)** e **entrada (devolução)** de patrimônio.

### Os 3 modos de operação
1. **`Entrega`:** exige o ID da requisição; registra itens lidos (incluindo itens extras que não estavam na lista original) e confirma via `POST /requisicoes/:id/separar`.
2. **`Devolução`:** exige o ID da requisição; confere os itens esperados, permite marcar **avaria** (com tipo e descrição) ou registrar **observação de item faltante**, e conclui via `POST /requisicoes/:id/finalizar-devolucao`.
3. **`Global` (`DEVOLUCAO_GLOBAL`):** não exige ID prévio; ao bipar o QR Code do equipamento, consulta `GET /equipamentos/:codigo/requisicao-ativa` e abre a devolução correspondente automaticamente.

### As 3 fases da leitura
1. **Fase 1 — Setup:** escolha o modo e informe o ID da requisição (exceto no modo Global), depois clique em **`Iniciar Leitor`**.
2. **Fase 2 — Leitura:** ligue/desligue a câmera conforme necessário. Também é possível marcar/desmarcar itens **tocando diretamente na lista**. Cada leitura aceita emite vibração (quando suportado).
3. **Fase 3 — Conferência:**
   - Na **Entrega:** revise itens lidos, remova enganos se necessário e clique em **`Confirmar e Entregar`**.
   - Na **Devolução:** itens lidos aparecem como **`Lido`** (com opção *Registrar Avaria neste item*); itens não lidos aparecem como **`Faltante`** (com campo de observação, gerando registro de ocorrência no histórico e status `COM_DEFEITO`). Clique em **`Confirmar Recebimento`**.

### Fila Offline
Se houver falha de conexão ao confirmar a leitura, o scanner salva as operações localmente em `localStorage` (`sync_queue`) para sincronização posterior.

> **Dica:** para uso em celular pelo navegador, a câmera normalmente exige **HTTPS** ou uso pelo app Android/Capacitor.

---

## 1.6 Agenda Pública (`/agenda`)

Visualização de consulta rápida dos eventos e reservas (acessível tanto pelo menu **Operacional** quanto pelo botão **`Acessar Agenda Pública`** na tela de login, sem exigir autenticação).

- Exibe os compromissos carregados de `/public/agenda` (entregas de equipamentos e reservas de locais), organizados por data e período do dia (**Manhã**, **Tarde**, **Noite**).
- Não permite criar, editar ou cancelar solicitações.

---

**Próximo:** [2. Categoria: Acervo →](./02-acervo.md)
