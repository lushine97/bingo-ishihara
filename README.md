# bingo-ishihara
Arquivo do bingo de Natal, ano a ano: brindes, sorteio, ranking, fotos e vídeos do dia.

Endereço da página (depois de ativar o GitHub Pages): https://lushine97.github.io/bingo-ishihara/

Esta versão funciona fora do Claude: os dados ficam no Firebase (do Google) e a página fica no GitHub Pages.

- **Qualquer pessoa com o link** vê os brindes, as fotos e o sorteio ao vivo, sem precisar de conta.
- **Só quem você autorizar** (pelo e-mail Google) cadastra brindes, mexe nos participantes e faz o sorteio.
- A lista de participantes só aparece para quem pode editar. Os azarões do ranking também, até você tocar em **Mostrar para todos**.
- **As fotos e vídeos do dia** ficam visíveis para qualquer pessoa com o link.
- As fotos ficam guardadas no próprio banco de dados (reduzidas), para não precisar do plano pago.
- A voz usa as vozes do navegador: no computador, use o Chrome ou o Edge, que já trazem vozes do Brasil.

Arquivos: `index.html` (a página), `firestore.rules` (as regras de acesso), `gifenc.esm.js` (biblioteca que monta o GIF do pódio) e este guia.

---

## 1. Criar o projeto no Firebase

1. Acesse **console.firebase.google.com** e entre com a sua conta Google.
2. Clique em **Criar um projeto** (ou *Add project*), dê um nome, por exemplo `bingo-natal`. Pode desativar o Google Analytics.
3. Na tela do projeto, clique no ícone **`</>` (Web)** para adicionar um app da Web. Dê um nome qualquer e **não** marque o Firebase Hosting.
4. Vai aparecer um trecho com `const firebaseConfig = { ... }`. Deixe essa tela aberta: você vai copiar `apiKey`, `authDomain`, `projectId` e `appId`.

## 2. Ligar o login com Google

1. No menu da esquerda: **Criação (Build) → Authentication → Vamos começar**.
2. Em **Método de login**, escolha **Google**, ative, escolha o seu e-mail de suporte e salve.

## 3. Criar o banco de dados

1. No menu: **Criação → Firestore Database → Criar banco de dados**.
2. Escolha a região **southamerica-east1 (São Paulo)** e o **modo de produção**.
3. Abra a aba **Regras**, apague tudo e cole o conteúdo do arquivo `firestore.rules`.
4. Nas regras, troque `seu-email@gmail.com` pelo **seu** e-mail Google e clique em **Publicar**.

## 4. Preencher o index.html

Abra o `index.html` aqui no GitHub e clique no lápis (Edit). Perto do começo do código, procure por `CONFIGURAÇÃO` e preencha:

```js
const FIREBASE_CONFIG = {
  apiKey: "...",        // copiado do passo 1
  authDomain: "...",
  projectId: "...",
  appId: "..."
};
const DONO_EMAIL = "seu-email@gmail.com"; // o mesmo das regras
```

Clique em **Commit changes** para salvar. Essas chaves podem ficar públicas no GitHub: quem protege os dados são as regras do passo 3.

## 5. Publicar no GitHub Pages

1. Neste repositório, vá em **Settings → Pages**.
2. Em *Source*, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** e salve.
3. Em 1 ou 2 minutos a página fica no ar em `https://lushine97.github.io/bingo-ishihara/`.

## 6. Autorizar o endereço no Firebase

1. No Firebase: **Authentication → Configurações (Settings) → Domínios autorizados**.
2. Clique em **Adicionar domínio** e coloque `lushine97.github.io` (sem `https://` e sem o nome do repositório).

## 7. Usar

1. Abra o endereço do GitHub Pages e toque em **Entrar para editar** (no topo), com o seu e-mail.
2. Na aba **Participantes**, no fim, tem a parte **Quem pode editar**: coloque o e-mail Google de cada ajudante, um por linha, e salve.
3. Mande o link para todo mundo. Quem não estiver na lista vê tudo, mas não edita.

## 8. Guardar cada ano e organizar o próximo

> **Já usava o site em 2026?** Refaça antes o passo 3: cole o `firestore.rules` atual na aba **Regras** e publique. Sem isso, os dados de 2026 continuam aparecendo, mas não dá para criar anos nem enviar fotos.

- **Trocar de ano**: toque no ano, no topo da página. Os dados de 2026 continuam onde estavam.
- **Novo ano**: toque em **+ Novo ano**. Dá para copiar os participantes e o número de partidas do ano aberto. Os brindes começam do zero.
- **Encerrar bingo**: protege os brindes, os participantes e o sorteio do ano contra mudanças sem querer. Fotos e vídeos continuam abertos, e dá para reabrir.
- **Ranking**: mostra os ganhadores e os azarões (quem participou e não ganhou nada), de um ano ou de todos. Prêmio sem nome de ganhador não conta: complete na aba **Sorteio**.
- **Pódio**: no topo do Ranking. **Compartilhar animação** gera um GIF e **Compartilhar imagem** gera uma foto, com ganhadores e azarões, para mandar no WhatsApp. No computador, use **Baixar** e anexe na conversa.
- **Fotos**: envie várias de uma vez. Elas são reduzidas para caber no plano gratuito (1 GB no total, alguns milhares de fotos), então guarde os originais.
- **Vídeos**: entram por link, porque o plano gratuito não guarda arquivos de vídeo. Suba no YouTube como **não listado**, ou no Google Drive com acesso para **qualquer pessoa com o link**, e cole o endereço. Link de álbum do Google Fotos também funciona, mas abre em outra aba.
- **Mandar o link direto**: o endereço guarda o ano e a aba, por exemplo `.../bingo-ishihara/#2026/fotos`.

---

## Dúvidas comuns

- **"Este endereço não está autorizado"** ao entrar: falta o passo 6.
- **"Não foi possível carregar os brindes"**: confira se as regras do passo 3 foram publicadas.
- **"O banco recusou"** ao criar um ano ou enviar foto: falta publicar as regras novas (passo 3).
- **Entrei, mas aparece "só visualização"**: o e-mail precisa estar igual nas regras e no `DONO_EMAIL` (para você) ou na lista "Quem pode editar" (para os ajudantes).
- **Custo**: o plano gratuito do Firebase (Spark) sobra para um bingo de família ou empresa.
- **Os brindes cadastrados no Claude** não passam automaticamente para esta versão: é preciso cadastrá-los de novo aqui.
- **Para mudar algo depois**: edite o `index.html` no GitHub (ícone de lápis) e salve. A página atualiza em 1 ou 2 minutos.
