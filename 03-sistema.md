# 3. Categoria: Sistema

A categoria **Sistema** é exclusiva do perfil **`ADMIN`** e concentra a administração de pessoas, relatórios gerenciais e exportação em PDF, integrações externas (app offline, WhatsApp e e-mail) e backup/restauração do banco de dados.

---

## Visão Geral dos Itens do Menu

| Item no menu | Rota | Perfil | Finalidade |
|---|---|---|---|
| **Usuários** | `/admin/usuarios` | `ADMIN` | Usuários com login, Solicitantes Avulsos, promoção de acesso e permissões por categoria |
| **Relatórios** | `/admin/relatorios` | `ADMIN` | Métricas consolidadas, históricos e exportação em PDF |
| **Integrações** | `/admin/integracoes` | `ADMIN` | App offline (QR + palavra-passe), WhatsApp (Baileys), SMTP e Zona de Perigo |
| **Backup & Seg.** | `/admin/backup` | `ADMIN` | Download/restauração `.db`, envio por e-mail e agendamento diário às 00h |

---

## 3.1 Usuários & Solicitantes (`/admin/usuarios`)

Gerencia tanto **usuários com login** (`ADMIN`, `ESTOQUISTA`, `SETOR`) quanto **Solicitantes Avulsos** (`AVULSO`).

### Filtros no topo
- **Todos**
- **Usuários com Login** (`role != AVULSO`)
- **Solicitantes Avulsos** (`role == AVULSO`)

### Cadastrar ou editar usuário/solicitante
1. **Nome Completo / Solicitante \*:** possui autocompletar com os contatos sincronizados do WhatsApp (quando conectado).
2. **WhatsApp (para fotos e avisos):** usado para notificações automáticas e tentativa de busca automática da foto de perfil no WhatsApp (`POST /auth/users/:id/sync-photo`).
3. **Tipo de Acesso / Perfil:**
   - **`AVULSO`** — Solicitante Avulso (sem login no painel; não exige e-mail/senha);
   - **`SETOR`** — Setor / Solicitante com login;
   - **`ESTOQUISTA`** — Scanner e controle de entregas/devoluções;
   - **`ADMIN`** — Administrador geral.
4. **E-mail (Login)** e **Senha** (mín. 6 caracteres; ao editar, deixe em branco para manter a senha atual).
5. **Cor no Calendário:** destaca visualmente os eventos desse usuário na grade mensal de **Solicitações**.
6. **Departamento e Categorias Permitidas** *(para `SETOR`)*: selecione quais categorias de equipamentos o setor pode visualizar e solicitar. Se nenhuma categoria for marcada, o setor não verá equipamentos.

### Conceder Acesso ao Sistema (Promover Avulso)
Permite transformar um **Solicitante Avulso** em usuário com login **preservando integralmente todo o histórico de empréstimos anteriores**:
1. Localize o registro avulso e acione a promoção (`/auth/users/:id/promote`).
2. Defina **E-mail de Login \***, **Senha**, **Perfil de Acesso \*** (`SETOR`, `ESTOQUISTA` ou `ADMIN`) e, se `SETOR`, as **Categorias de Equipamentos Permitidas**.
3. Confirme para liberar o acesso.

### Exclusão
Ao excluir um usuário, suas **reservas de local** são removidas e as **requisições antigas** permanecem no histórico desvinculadas (`usuarioId = null`).

---

## 3.2 Relatórios (`/admin/relatorios`)

Consolidação analítica do acervo, empréstimos, devoluções, avarias e solicitantes (dados de `GET /relatorios/geral`).

### Abas / Visões disponíveis
- **Visão Geral:** resumo com *Total Acervo*, *Disponíveis*, *Emprestados*, *Com Defeito* e *Baixados*, além de **Últimas Avarias** e **Requisições Ativas**.
- **Itens Emprestados:** lista cada equipamento atualmente em `EMPRESTADO`, patrimônio, responsável atual, data do empréstimo e frequência de uso (`quantidadeUso`).
- **Em Manutenção / Avarias:** exibe equipamentos em `COM_DEFEITO`, recebidos com defeito ou com avaria aberta, motivo e total de vezes na manutenção.
- **Ranking / Por Solicitante:** permite filtrar entre *Todos*, *Avulsos* e *Com Login*, buscar por nome/departamento/WhatsApp e consultar total de requisições, itens pegos e itens ativos.
- **Histórico Detalhado de Empréstimos & Entradas:** combina requisições de materiais, eventos completos e reservas exclusivas de espaço físico, mostrando saída (data e operador), entrada (data e operador), itens agrupados e avarias registradas.

### Exportação para PDF
Clique em **`Exportar para PDF`** para baixar `relatorio-analitico-estoque.pdf` gerado com `jsPDF` + `autoTable`, contendo:
1. Resumo do acervo;
2. Histórico de empréstimos e entradas (agrupado por solicitante);
3. Últimas avarias registradas;
4. Ranking de usuários;
5. Requisições ativas / aparelhos emprestados e em manutenção.

---

## 3.3 Integrações & Sistema (`/admin/integracoes`)

Centraliza integrações externas e manutenção crítica de dados.

### 1. Sincronização do App Offline
- Exibe um **QR Code de sincronização** (`/sync/qr-payload`) para apontar o aplicativo mobile offline ao servidor.
- **Palavra-passe de Autenticação (`x-sync-password`):** se definida, o aplicativo mobile precisa enviar exatamente essa senha nos cabeçalhos de descoberta e sincronismo (`/sync/ping`, `/sync/pull`, `/sync/push`). Deixe vazio para permitir login livre.

### 2. Conexão WhatsApp (Baileys)
- Exibe o estado atual: **`CONECTADO`**, **`AGUARDANDO_QR`**, **`MODO_ESPERA`** ou **`DESCONECTADO`**.
- Para conectar: escaneie o QR Code com o celular (*WhatsApp → Aparelhos Conectados*). A tela atualiza automaticamente a cada 5 segundos enquanto aguarda conexão.
- Botões disponíveis: **`Iniciar Conexão` / `Gerar Novo QR Code`** e **`Desconectar`**.
- A API também dispõe de teste de envio (`POST /configuracoes/whatsapp/teste`) e busca de foto de perfil por telefone (`POST /configuracoes/whatsapp/buscar-foto`).

### 3. Servidor de E-mail (SMTP)
Configure:
- **Host SMTP** (ex.: `smtp.gmail.com`)
- **Porta SMTP** (`465` SSL ou `587` TLS)
- **E-mail de Envio**
- **Senha (App Password)** — no Gmail, recomenda-se ativar verificação em 2 etapas e usar Senha de App.

Clique em **`Salvar Configurações`**.

### 4. Zona de Perigo — Limpar Banco de Dados
O botão **`Limpar Tudo`** (`DELETE /database/limpar-pedidos`) exige digitar **`CONFIRMAR`** e executa uma limpeza irreversível:
- Apaga todas as requisições, itens de requisição, avarias ligadas a requisições e reservas de locais;
- Volta equipamentos para `DISPONIVEL` (mantendo `COM_DEFEITO` e `EM_MANUTENCAO` inalterados).

> **Recomendação:** faça sempre um backup em **Backup & Seg.** antes de executar qualquer operação na Zona de Perigo.

---

## 3.4 Backup & Segurança (`/admin/backup`)

Gerenciamento de cópias de segurança do banco SQLite (`.db`) e restauração.

### Exportar / Baixar Backup
- **`Baixar Arquivo Localmente`:** faz download imediato de `backup-estoque-AAAA-MM-DD.db` (`GET /backup/download`).
- **Enviar por e-mail:** informe um *E-mail de Destino* para disparar o arquivo `.db` como anexo (`POST /backup/export`).

### Restaurar Backup
> **Atenção:** operação **irreversível** — substitui integralmente o banco atual pelo arquivo enviado.

1. Selecione um arquivo **`.db`** gerado pelo próprio sistema.
2. Clique em **`Restaurar Sistema`** (`POST /backup/import`) e confirme.
3. Internamente, a API desconecta o Prisma, gera uma cópia temporária `.bak` de segurança, substitui o banco pelo arquivo enviado e reconecta (revertendo automaticamente para `.bak` em caso de falha de cópia).

### Backup Automático Diário
- Preencha **E-mail para Receber Backups Automáticos Diários** e salve as credenciais SMTP na mesma tela.
- O agendador verifica a cada 5 minutos e dispara o backup diariamente na janela da meia-noite (`00h`).

> Confira também a [observação técnica sobre chaves SMTP no backup](./04-acesso-e-suporte.md#pontos-de-atenção-técnicos) antes de depender exclusivamente do envio automático.

---

**Anterior:** [← 2. Acervo](./02-acervo.md) · **Próximo:** [4. Acesso, Celular e Suporte →](./04-acesso-e-suporte.md)
