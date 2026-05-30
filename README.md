# Chaves & Giannini — Deploy no Vercel

Esta pasta contém o site pronto para publicar. São dois arquivos autônomos
(HTML único, com CSS, scripts e imagens embutidos) e a navegação entre eles
já funciona:

```
deploy/
├── index.html              → site institucional (home)
└── auxilio-acidente.html   → landing do simulador de Auxílio-Acidente
```

O botão "Fazer simulação" da home abre `auxilio-acidente.html`, e a landing
volta para `index.html` — tudo por caminho relativo, então funciona em
qualquer hospedagem estática.

## Como publicar no Vercel

### Opção A — arrastar e soltar (mais rápida, sem instalar nada)
1. Acesse https://vercel.com e faça login.
2. Vá em **Add New → Project → Deploy** (ou use https://vercel.com/new).
3. Arraste a pasta `deploy/` inteira para a área de upload.
4. Clique em **Deploy**. Pronto — o Vercel gera a URL pública.

### Opção B — pela linha de comando (Vercel CLI)
```bash
npm i -g vercel        # instala a CLI (uma vez)
cd deploy              # entre nesta pasta
vercel                 # primeira publicação (preview)
vercel --prod          # publica em produção
```

### Domínio próprio
No painel do projeto no Vercel: **Settings → Domains → Add** e aponte o seu
domínio (ex.: chavesegiannini.com.br). O Vercel cuida do HTTPS automaticamente.

## Observações
- O **mapa do Google** e algumas fotos de sócios carregam da internet — normal,
  precisam de conexão (como qualquer embed do Google Maps).
- Para alterar conteúdo depois, edite os arquivos-fonte em
  `ui_kits/marketing-site/` e gere os arquivos empacotados novamente; depois
  basta refazer o deploy.
