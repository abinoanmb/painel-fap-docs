# 2. Categoria: Acervo

A categoria **Acervo** é exclusiva do perfil **`ADMIN`** e concentra o cadastro estrutural do inventário: equipamentos individuais com patrimônio e QR Code, categorias e tipos, espaços físicos e tipos de avaria.

---

## Visão Geral dos Itens do Menu

| Item no menu | Rota | Perfil | Finalidade |
|---|---|---|---|
| **Equipamentos** | `/admin/equipamentos` | `ADMIN` | Cadastro unitário/em lote, fotos, edição, filtros, detalhes e impressão de etiquetas QR |
| **Categorias** | `/admin/categorias` | `ADMIN` | Classificação principal e subtipos de equipamento |
| **Locais** | `/admin/locais` | `ADMIN` | Auditórios, salas e espaços disponíveis para reserva |
| **Avarias** | `/admin/avarias` | `ADMIN` | Catálogo de tipos de defeito/avaria |

> A rota **`/admin/reservas`** também existe na aplicação para aprovação/edição direta de reservas de locais (`AGUARDANDO`, `CONFIRMADA`, `CANCELADA`), mas não fica exibida na barra lateral principal.

---

## 2.1 Equipamentos (`/admin/equipamentos`)

Gerencia cada item físico do estoque. No topo há uma alternância rápida entre as abas **`Acervo`** e **`Tipos de Avaria`**.

### Como cadastrar equipamentos (unitário ou em lote)
1. **Foto (opcional):** clique ou arraste uma imagem. O sistema comprime automaticamente no navegador (até ~`0,5 MB` / `1024 px`) e envia via `/upload`.
2. **Nome:** descrição clara do item (ex.: `Câmera Sony A7III`). Itens com o mesmo nome são agrupados automaticamente no carrinho da tela de **Solicitações**.
3. **Quantidade a Cadastrar:** informe `1` ou mais unidades.
   - O sistema gera códigos únicos automaticamente no formato **`CAT-TIP-NNNNN`** (3 letras da categoria + 3 letras do tipo + número aleatório de 4 a 5 dígitos).
4. **Categoria e Tipo:** obrigatórios para geração do código e filtragem por setor.
5. **Registrar com defeito inicial (opcional):**
   - Disponível apenas para cadastro individual (não é permitido cadastrar em lote com defeito).
   - Exige selecionar um **Tipo de Avaria** — ou criar um na hora pelo botão **`+ Novo`**.
6. **Visível para Solicitação (Empréstimo Público):** controla se o item aparece disponível para empréstimo nas solicitações.
7. Clique em **`Cadastrar Equipamento`**.

### Edição, status e resolução de avarias
Ao editar um item existente:
- O **código de patrimônio** fica bloqueado na interface após o cadastro.
- É possível alterar nome, foto, categoria, tipo, visibilidade para empréstimo e **Status de Conservação**:
  - `DISPONIVEL` — ao salvar como `DISPONIVEL` **sem** informar nova avaria, todas as avarias abertas desse item são marcadas automaticamente como resolvidas (`resolvido = true`).
  - `EMPRESTADO`
  - `COM_DEFEITO` — adicionar uma nova avaria muda automaticamente o status de `DISPONIVEL` para `COM_DEFEITO`.
  - `EM_MANUTENCAO`
  - `INDISPONIVEL` (perdido/quebrado)

### Visualização, filtros e detalhes
- Filtros combináveis: **Categoria**, **Tipo** (habilitado após escolher uma categoria) e **Avaria** (*Todos*, *Qualquer Defeito* ou um tipo específico).
- Alterne entre visualização em **Tabela** e **Grade (cards)**.
- Clique em qualquer linha ou card para abrir **Detalhes do Equipamento** (foto ampliada, patrimônio, status, permissão de empréstimo e histórico de avarias em aberto).

### Impressão de etiquetas QR Code
1. Marque a caixa de seleção dos equipamentos desejados (ou o checkbox no cabeçalho para selecionar todos).
2. Clique em **`Imprimir X Etiquetas`** no topo.
3. No modal **Visualização de Etiquetas**, clique em **`Imprimir Agora`**.
4. Cada etiqueta contém o código de patrimônio, o nome do equipamento e um QR Code apontando para `/equipamento/<codigoPatrimonio>`.

### Exclusão
O botão de lixeira remove o equipamento **junto com todo o seu histórico de avarias e vínculos de itens em requisições**. Essa ação é irreversível.

---

## 2.2 Categorias e Tipos (`/admin/categorias`)

Organiza o acervo em dois níveis: **Categoria** → **Tipos de Equipamento**.

### Categorias
- **Criar:** digite o nome em **Nova Categoria** (ex.: *Áudio*, *Iluminação*, *Vídeo*) e clique em **`Adicionar`**.
- **Editar:** clique no ícone de lápis, ajuste o nome e pressione `Enter` (ou clique fora).
- **Excluir:** só é permitido quando não há tipos nem equipamentos vinculados.

> **Permissão por setor:** as categorias cadastradas aqui são usadas na tela de **Usuários** para restringir o que cada usuário do perfil **`SETOR`** consegue ver e solicitar.

### Tipos de equipamento
1. Clique em **`Ver Tipos / Cadastrar`** em uma categoria.
2. Digite o nome do novo tipo (ex.: *Microfone*, *Refletor*, *Tripé*) e clique em **`Adicionar`**.
3. Use os ícones de lápis/lixeira em cada tipo para editar ou excluir (bloqueado se houver equipamentos vinculados).

---

## 2.3 Locais (`/admin/locais`)

Cadastro dos espaços físicos reserváveis (auditórios, salas de reunião, estúdios etc.).

- **Cadastrar / Editar:** informe **Foto do Espaço** (opcional), **Nome do Local** (único) e **Capacidade (Pessoas)**, depois clique em **`Cadastrar`** (ou **`Atualizar`**).
- **Excluir:** clique na lixeira do card. Se houver reservas vinculadas ao local, a exclusão é bloqueada.
- **Disponibilidade:** ao montar uma solicitação de evento no calendário, o sistema verifica sobreposição de horários e sinaliza espaços já ocupados.

---

## 2.4 Avarias (`/admin/avarias`)

Catálogo padronizado de defeitos (**Tipos de Avaria**) que podem ser vinculados a equipamentos no cadastro, na edição ou durante a conferência de devolução no **Scanner QR**.

- **Cadastrar:** informe **Nome (Resumo do Defeito)** (ex.: *Tela trincada*, *Cabo rompido*, *LED queimado*) e **Descrição Detalhada** (opcional).
- **Editar / Excluir:** pelos botões na listagem.
- Esse mesmo catálogo pode ser acessado diretamente pela aba **`Tipos de Avaria`** dentro de **Equipamentos** ou criado rapidamente pelo botão **`+ Novo`** durante o cadastro/edição de um equipamento.

---

**Anterior:** [← 1. Operacional](./01-operacional.md) · **Próximo:** [3. Categoria: Sistema →](./03-sistema.md)
