# 4. Acesso, Celular e Suporte

Este guia cobre login, primeiro acesso, gerenciamento de perfil, páginas públicas acessadas por links/QR Code, uso em celular e pontos de atenção encontrados na arquitetura atual.

---

## 4.1 Login e Primeiro Acesso

### Tela de Login (`/login`)
- Aceita **Nome de Usuário ou E-mail** + **Senha**.
- Oferece o botão **`Acessar Agenda Pública`**, que abre `/agenda` sem necessidade de login.
- A sessão fica armazenada em `localStorage` (`@SlaveEstoque:token`) com validade JWT de `7` dias.

### Primeiro Acesso (`/force-config`)
Quando o sistema sobe sem nenhum `ADMIN` cadastrado, o servidor cria a conta padrão de primeiro acesso (`admin@admin.com`) e exibe a orientação na tela de login. A rota `/force-config` (e o endpoint `/auth/setup-admin`) permite definir imediatamente o e-mail e senha definitivos do administrador principal.

---

## 4.2 Meu Perfil (`/perfil`)

Disponível para qualquer usuário autenticado:
- Exibe **Nome de Usuário**, **Setor/Departamento**, **E-mail**, **WhatsApp** e **Perfil (`role`)**.
- Dados cadastrais só podem ser alterados pelo **`ADMIN`** em **Sistema → Usuários**.
- Permite **Alterar Senha** informando *Senha Atual*, *Nova Senha* e *Confirmar Nova Senha* (`PUT /auth/me/password`).

---

## 4.3 Rotas Públicas (Sem Login)

| Rota | Origem | Finalidade |
|---|---|---|
| `/agenda` | Botão na tela de login ou menu | Consulta aos eventos e reservas confirmadas/pendentes |
| `/equipamento/:codigo` | Leitura da etiqueta QR Code impressa no Acervo | Ficha pública com foto, nome, patrimônio, categoria, status (`Disponível`, `Em Uso`, `Com Defeito`), responsável atual (se emprestado) e defeitos registrados |
| `/aceite/:token` | Link de aceite enviado ao solicitante | **Termo de Responsabilidade Digital**: exibe lista de materiais e eventuais avarias prévias; ao confirmar, libera o empréstimo e dispara notificação |

---

## 4.4 Como Acessar e Usar no Celular

1. Mantenha o **Painel FAP** aberto no computador servidor.
2. Conecte o celular na **mesma rede Wi-Fi/LAN** do computador.
3. No navegador do celular, acesse `http://<IP-DO-PC>:3000` (a API responde automaticamente na porta `3333`).
4. Para criar um ícone na tela inicial:
   - **Android (Chrome):** menu `⋮` → **Adicionar à tela inicial**.
   - **iPhone (Safari):** **Compartilhar** → **Adicionar à Tela de Início**.

### Requisitos de rede
- A porta **TCP `3333`** (API) e a porta **TCP `3000`** (interface web) precisam estar liberadas no Firewall do Windows. Há um script pronto em `resources\api\liberar_porta_firewall.bat` (executar como Administrador) para liberar a porta `3333`.
- Em navegadores móveis, o acesso à **câmera no Scanner QR** costuma exigir **HTTPS**.
- Se usar o **APK Android** (`painel-estoque.apk`), verifique o endereço `VITE_API_URL` antes de gerar o build: dentro de um WebView Capacitor, `window.location.hostname` é `localhost`, então um APK compilado com `localhost:3333` não descobrirá automaticamente o IP do servidor na rede.

---

## 4.5 Pontos de Atenção Técnicos

Itens observados na análise do código atual (`Painel FAP` e API) que ajudam a evitar surpresas no suporte:

1. **Menu `Dashboard Geral` vs. permissão:** o item aparece na barra lateral para `ADMIN` e `ESTOQUISTA`, mas a rota `/admin/dashboard` e a API `/dashboard/metrics` aceitam apenas `ADMIN` (um `ESTOQUISTA` é redirecionado para `/`).
2. **Parâmetro `modo=SEPARACAO` no Scanner:** botões antigos de separação podem navegar para `/scanner?req=...&modo=SEPARACAO`, enquanto o `ScannerQR` opera nos modos `ENTREGA`, `DEVOLUCAO` e `DEVOLUCAO_GLOBAL`.
3. **Chaves SMTP entre Integrações e Backup:** a rota `/configuracoes/email` salva as credenciais no banco em **minúsculas** (`smtp_host`, `smtp_port`, `smtp_user`, `smtp_pass`), enquanto o exportador/agendador de backup (`backup.routes.ts` e `backupAuto.ts`) consulta em **maiúsculas** (`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_BACKUP_EMAIL`). Caso o envio automático/manual por e-mail acuse falta de credenciais SMTP mesmo após salvar, essa divergência de chaves é a causa provável — utilize o **Download Local** até que as chaves sejam padronizadas.
4. **Caminho do banco no backup:** `backup.routes.ts` e `backupAuto.ts` leem `DATABASE_URL` (fallback `./prisma/dev.db`); no app empacotado, confirme sempre se o backup baixado corresponde ao banco ativo em `%APPDATA%\fap-painel\dev.db`.
5. **Segurança da cópia manual:** antes de substituir ou copiar `dev.db` manualmente pelo Windows, **feche o `Painel FAP.exe`** para evitar bloqueio ou corrupção do arquivo SQLite.

---

**Anterior:** [← 3. Sistema](./03-sistema.md) · **Início:** [Visão Geral](./README.md)
