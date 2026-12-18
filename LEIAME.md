# Minhas finanças — versão celular (Android e iPhone)

App instalável (PWA). Depois de instalado, abre pelo ícone, funciona sem internet
e guarda tudo num banco local do próprio celular (IndexedDB).

## 1. Hospedar uma vez (GitHub Pages, grátis)

1. Crie um repositório público no GitHub, por exemplo `minhas-financas`.
2. Envie todos os arquivos desta pasta para a raiz do repositório
   (index.html, sw.js, manifest.webmanifest e os três .png).
3. No repositório: Settings → Pages → Source: "Deploy from a branch" → branch `main`, pasta `/ (root)` → Save.
4. Em um ou dois minutos o app fica em `https://SEU_USUARIO.github.io/minhas-financas/`.

O código fica público, mas os seus dados não: eles nunca saem do celular.

## 2. Instalar no celular

Mande o link para você no WhatsApp e:

- **Android (Chrome):** abra o link no Chrome → menu ⋮ → "Instalar app" ou "Adicionar à tela inicial".
- **iPhone:** abra o link no **Safari** (no WhatsApp, toque e segure o link → "Abrir no Safari"),
  toque em Compartilhar (quadrado com seta) → "Adicionar à Tela de Início".

Abra pelo ícone uma vez com internet. Daí em diante funciona offline.
No iPhone, use sempre pelo ícone: os dados do app instalado ficam separados dos do Safari.

## 3. Backup e dados do computador

- Os dados ficam só naquele celular. Se trocar de aparelho ou apagar o app, eles se perdem.
- Use "Enviar backup" de vez em quando: ele abre o compartilhamento e você manda o CSV para você no WhatsApp ou e-mail.
- Para trazer o que está no computador: exporte o CSV na versão do PC, mande para o celular e use "Importar CSV".
  O mesmo vale no sentido contrário.

## Atualizar o app

Ao mudar qualquer arquivo, troque `VERSAO` no `sw.js` (ex.: `financas-v2`) e envie de novo para o GitHub.
Os celulares pegam a versão nova na próxima vez que abrirem com internet. Os dados não são apagados.

## Senha

Em "Categorias, metas e backup" → "Senha do app" você cria uma senha de 4 a 8 números.
O app pede a senha ao abrir e sempre que volta do segundo plano. Se esquecer, a única saída é
"Esqueci a senha" → apagar todos os dados e importar o último backup.
