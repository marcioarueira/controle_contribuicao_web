# Controle de Contribuição

Aplicação web leve, offline-first e sem etapa de build para controle mensal de contribuições de alunos, com separação por **corda** e **faixa etária**, foco em **performance**, **usabilidade**, **visibilidade**, **rastreabilidade** e sincronização gratuita em tempo real via **Firebase (Plano Spark)**.

## Como usar (Modo Local — sem custo e sem cadastro)

1. Abra [index.html](index.html) diretamente no navegador (funciona offline via `file://` ou em qualquer hospedagem estática gratuita como Firebase Hosting, GitHub Pages, Netlify, Cloudflare Pages ou Vercel).
2. Use o seletor de mês no topo (`◀` / `▶` / `Hoje`) para navegar entre competências.
3. Clique em **+ Novo aluno** para cadastrar participantes com **corda**, **data de nascimento** (calcula idade e faixa etária automaticamente), telefone e valor mensal opcional.
4. Personalize as **cores das cordas** e as **faixas etárias** em **Ajustes → Parâmetros do controle**.
5. Registre pagamentos com 1 clique pelo painel **Visão Geral** / aba **Alunos**, ou com detalhes completos (forma de pagamento e comprovante/referência) na aba **Pagamentos**.
6. Gere e copie o quadro na aba **WhatsApp** (geral, agrupado por corda, ou filtrado por corda / faixa etária).

> No modo local, os dados ficam salvos no `localStorage` do navegador (`controle_contribuicao_v2`). Faça backups periódicos em **Ajustes → Exportar backup JSON**.

## Uso simultâneo gratuito — Firebase (Firestore + Auth)

O **Firebase (Plano Spark)** é gratuito, não exige cartão de crédito, **não pausa por inatividade** e oferece **50.000 leituras/dia**, **20.000 gravações/dia**, **tempo real** e **cache offline automático** no celular e computador.

### Passo a passo (cerca de 5 minutos)

1. Acesse https://console.firebase.google.com e clique em **Criar um projeto** (pode desativar o Google Analytics se preferir).
2. No menu lateral, abra **Criação → Authentication → Vamos começar** e ative o método **E-mail/senha**.
   - Na aba **Users**, clique em **Adicionar usuário** para cadastrar o e-mail e senha de cada responsável.
   - Copie o **UID** gerado para cada usuário.
3. No menu lateral, abra **Criação → Firestore Database → Criar banco de dados** (escolha modo produção e região `southamerica-east1` — São Paulo, se disponível).
4. Na aba **Regras** do Firestore, cole todo o conteúdo de [firebase/firestore.rules](firebase/firestore.rules) e clique em **Publicar**.
5. Na aba **Dados** do Firestore, crie a coleção `membros_autorizados`:
   - **ID do documento**: cole o **UID** do responsável (copiado no passo 2).
   - **Campos**:
     - `email` (string): e-mail do responsável
     - `nome` (string): ex.: `Responsável Principal`
     - `papel` (string): `admin` *(para leitura apenas, use `leitura`)*
6. Clique na engrenagem ⚙️ (**Configurações do projeto**) → **Geral** → adicione um app **Web (`</>`)** e copie:
   - `projectId` (**Project ID**)
   - `apiKey` (**Web API Key**)
   - `authDomain` *(opcional — preenchido automaticamente como `<projectId>.firebaseapp.com`)*
7. Abra o app na aba **Ajustes → Nuvem gratuita (Firebase)**, preencha esses campos, informe e-mail/senha e clique em **Conectar e entrar**.
8. Se você já tinha alunos/pagamentos no modo local, clique em **Enviar dados locais para o Firebase** uma única vez para migrar tudo.

> **Garantia contra duplicidade em uso simultâneo:** no Firestore, cada pagamento usa ID determinístico `${alunoId}_${mes}` — mesmo se dois responsáveis clicarem em **Pagar** ao mesmo tempo, não cria pagamento duplicado.

> **Rastreabilidade real:** a coleção `auditoria` é **append-only** (as regras bloqueiam edição e exclusão pelo cliente) e registra automaticamente o `autorEmail` e `autorUid` de quem fez cada ação.

## Principais funcionalidades

### Separação por Corda e Idade
- **Cordas configuráveis** (padrão ABADÁ-Capoeira: 17 cordas, de `Crua` a `Branca`, incluindo as combinações de cores — edite em **Ajustes**). Registros de graduações antigas são preservados.
- **Aba História** com contexto histórico e referência da UNESCO; **Sobre a Capoeira** apresenta a expressão cultural e significados simbólicos gerais das cordas, que variam conforme o grupo.
- **Faixas etárias configuráveis** (padrão: `Infantil: 0-11`, `Juvenil: 12-17`, `Adulto: 18-39`, `Master: 40-120`), calculadas automaticamente pela data de nascimento.
- **Resumo no painel Visão Geral**: cards **Situação por corda** e **Situação por faixa etária** com barra de progresso e total arrecadado.
- **Filtros e ordenação** na aba **Alunos** por corda, faixa etária e idade (menor→maior / maior→menor).
- **Quadro WhatsApp** com filtro por corda/faixa etária e opção **Agrupar lista por corda**.
- **Exportação CSV** inclui `Corda`, `Nascimento`, `Idade` e `Faixa Etária`.

### Visibilidade, Usabilidade, Rastreabilidade e Performance
- Seletor global de competência, 5 KPIs clicáveis, gráfico SVG (últimos 6 meses) e extrato anual (12 meses) por aluno.
- Pagamento rápido em 1 clique com toast **Desfazer**, edição completa, lembrete individual copiável e fallback de cópia para `file://`.
- Aba **Auditoria** com histórico cronológico, diff `antes`/`depois` e exibição do autor (`autorEmail` no modo Firebase).
- Backup/restauração JSON (compatível com `v1` e `v2`, modos **Mesclar** ou **Substituir tudo**) e verificação automática de integridade.
- Índices em memória (`Map`/`Set`), renderização sob demanda por aba, busca com debounce (120 ms) e modo de impressão (`@media print`).

## Instalar no Celular e PC (PWA + Firebase Hosting grátis)

O projeto já está pronto como **PWA (Progressive Web App)** com `manifest.json`, **Service Worker offline (`sw.js`)**, ícones (`192×192`, `512×512`, `maskable`, `apple-touch-icon` e SVG), emblema da AMA Capoeira e atalhos rápidos (`Resumo`, `Alunos`, `Pagamentos`, `WhatsApp`).

### 1. Publicar grátis no Firebase Hosting (`https://seu-projeto.web.app`)
Requisito único no PC: [Node.js](https://nodejs.org) instalado.

```bash
npm install -g firebase-tools
firebase login
```

Na pasta do projeto (`controle_contribuicao_web`), copie `.firebaserc.example` para `.firebaserc` colocando seu **Project ID** do Firebase, e publique:

```bash
firebase deploy
```

Esse comando já publica o **site PWA** (HTTPS automático e grátis) e as **regras do Firestore** (`firebase/firestore.rules`) de uma vez!

### 2. Instalar como aplicativo (custo zero)
- **Android (Chrome/Edge):** abra a URL publicada e toque em **Instalar** (ou botão **📲 Instalar** no topo do app).
- **iPhone/iPad (Safari):** toque em **Compartilhar → Adicionar à Tela de Início**.
- **PC (Chrome/Edge):** clique em **Instalar** na barra de endereços (ou **📲 Instalar** no topo) — abre em janela própria com ícone na Área de Trabalho / Menu Iniciar.

### 3. Gerar `.apk` (Android) ou pacote Windows (opcional, grátis)
Depois de publicar no Firebase Hosting, você pode colar a URL `https://seu-projeto.web.app` em https://www.pwabuilder.com para gerar gratuitamente:
- **Android:** arquivo `.apk` / `.aab` (instalável direto no celular sem pagar taxa da Play Store).
- **Windows:** pacote instalável para PC.

## Estrutura do projeto

- [index.html](index.html) — Aplicação completa (HTML, CSS e JavaScript em arquivo único, zero etapa de build).
- [manifest.json](manifest.json) — Manifesto PWA com metadados, ícones e atalhos rápidos.
- [sw.js](sw.js) — Service Worker para carregamento rápido e suporte offline do app shell.
- [icons/](icons/) — Ícones PNG (`32`, `180`, `192`, `512`, `maskable`), SVG, PDF original e emblema AMA Capoeira.
- [firebase.json](firebase.json) / [.firebaserc.example](.firebaserc.example) — Configuração de deploy gratuito no Firebase Hosting + Firestore Rules.
- [firebase/firestore.rules](firebase/firestore.rules) — Regras de segurança do Firestore (acesso por papel, validação de dados e auditoria append-only).
- [README.md](README.md) — Documentação de uso, Firebase, PWA e publicação.
