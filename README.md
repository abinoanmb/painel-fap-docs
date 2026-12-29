# Manual de Uso — Painel FAP (EstoquePRO)

Documentação em formato **GitDoc** do sistema **Painel FAP / EstoquePRO** (*Slave Estoque*), voltado à gestão de empréstimos de equipamentos, reservas de espaços físicos, controle de avarias e administração do acervo.

> **Base de referência:** interface ativa em `http://localhost:3000` (build de produção em `C:\Program Files\Painel FAP\resources\pwa`) e API backend na porta `3333` (`C:\Program Files\Painel FAP\resources\api`).

---

## Sumário das Categorias

| Categoria | Público | Conteúdo |
|---|---|---|
| [**1. Operacional**](./01-operacional.md) | `ADMIN`, `ESTOQUISTA`, `SETOR` e Público | Dashboard Geral, Solicitações, Meus Pedidos, Entregas & Devoluções, Scanner QR e Agenda Pública |
| [**2. Acervo**](./02-acervo.md) | `ADMIN` | Equipamentos (com etiquetas QR Code), Categorias e Tipos, Locais e Tipos de Avaria |
| [**3. Sistema**](./03-sistema.md) | `ADMIN` | Usuários & Solicitantes Avulsos, Relatórios & PDF, Integrações (App Offline, WhatsApp, SMTP) e Backup & Segurança |
| [**4. Acesso, Celular e Suporte**](./04-acesso-e-suporte.md) | Todos | Login, primeiro acesso, perfil, links públicos (Termo de Aceite e QR de patrimônio), uso no celular e pontos de atenção técnicos |

Veja também o índice de navegação em árvore em [`SUMMARY.md`](./SUMMARY.md).

---

## Perfis de Acesso (Roles)

O sistema organiza permissões em **4 perfis** registrados no banco SQLite:

| Perfil | Pode fazer login? | Acesso principal |
|---|---|---|
| **`ADMIN`** | Sim | Acesso integral a **Operacional**, **Acervo** e **Sistema** |
| **`ESTOQUISTA`** | Sim | Acesso a **Operacional** (Solicitações, Entregas & Devoluções, Scanner QR e Agenda Pública) |
| **`SETOR`** | Sim | Solicita eventos/materiais, vê apenas as **categorias permitidas** ao seu usuário, acompanha **Meus Pedidos** e confirma recebimento |
| **`AVULSO`** | Não | Cadastro leve criado durante empréstimos rápidos ou solicitações externas; mantém histórico e pode ser promovido a usuário com login pelo `ADMIN` |

---

## Ciclo de Vida de uma Requisição

```mermaid
flowchart LR
    A["PENDENTE / AGUARDANDO"] --> B["AGUARDANDO_SEPARACAO / EM_SEPARACAO"]
    B --> C["AGUARDANDO_ACEITE"]
    C --> D["EMPRESTADO"]
    D --> E["AGUARDANDO_DEVOLUCAO"]
    E --> F["DEVOLVIDO"]
    A --> G["CANCELADO / RECUSADO"]
    B --> G
```

- **Reserva de espaço físico** vinculada ao evento segue os status `AGUARDANDO` → `CONFIRMADA` (ou `CANCELADA`).
- **Status de condição do equipamento:** `DISPONIVEL`, `EMPRESTADO`, `COM_DEFEITO`, `EM_MANUTENCAO`, `INDISPONIVEL` / `BAIXADO`.

---

## Endereços Locais do Ambiente Desktop

Quando o **Painel FAP** está aberto no computador servidor:

| Serviço | URL local | Função |
|---|---|---|
| Interface Web (PWA) | `http://localhost:3000` | Painel usado no navegador do PC e da rede local |
| API Backend | `http://localhost:3333` | Comunicação REST, uploads, WhatsApp, backup e sync |
| Banco de Dados ativo | `%APPDATA%\fap-painel\dev.db` | SQLite usado em execução pelo app desktop |
| Fotos enviadas | `%APPDATA%\fap-painel\uploads\` / `resources\api\src\uploads\` | Imagens de equipamentos e locais |

> Para acessar de outro dispositivo na mesma rede (como celular), troque `localhost` pelo IPv4 do computador servidor. O frontend substitui `localhost` pelo hostname atual automaticamente.
