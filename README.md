# Offplay Kids Studio (`rlwgoes/offplaykids-studio`)

Repositório de geração de mídia e produtos da **Offplay Kids** (personagem Meinha, fichas A4 em PDF, vídeos 9:16 e carrosséis 1080×1350).

## Estrutura do repositório

```text
offplaykids-studio/
├── char/          # Assets, poses e abertura animada (3,8 s) da personagem Meinha
├── ficha/         # Templates HTML/CSS/SVG de fichas A4 retrato para PDFs dos kits
├── promo/         # Composições Remotion 9:16 (1080×1920, 30 fps) para vídeos "como brincar" e apresentações
├── carrosseis/    # Templates 1080×1350 para carrosséis semanais
├── scripts/       # Scripts de renderização, geração de PDF e conferência em contact sheet
├── package.json   # Stack base instalada: Remotion 4 + React 19
└── README.md
```

## Regras visuais e de marca (`knowledge/marca.md`)

- **Tipografia:** Títulos em `Fredoka 600/700`, texto em `Nunito`.
- **Paleta oficial:**
  - `ink`: `#1F2A44` (texto e contornos)
  - `tomate`: `#E4472A` (cor da Meinha)
  - `sol`: `#FFC23D` (cor da Meinha)
  - `agua`: `#14A38B` (cor da Meinha)
  - `ceu`: `#3D9BE9` (fundo atrás da Meinha)
  - `creme`: `#FFF8EE` (fundo das páginas)
- **Regra fixa de contraste:** fundo logo atrás da Meinha nunca usa amarelo (`sol`), tomate, verde-água (`agua`) nem creme. Usar azul (`ceu` `#3D9BE9`) ou outra cor fora da paleta dela.
- **Formatos:**
  - Vídeo: 9:16, 1080×1920, 30 fps, abertura Meinha + pipa (3,8 s), **sem narração ElevenLabs** (decisão de 25/11/2026).
  - Carrossel: 1080×1350.
  - PDF: A4 retrato (título, chips de idade/pessoas/tempo/onde, material, 3–5 passos, mais fácil/mais difícil, dica da Meinha, aviso de segurança, QR + link `offplaykids.com/v/NN`).
- **Proibições:** sem rosto de criança real, sem promessas de desenvolvimento, sem produtos travados (`Colo e Chão`, `Oficina de papel`, `Pet`, versão `EN`).

## Requisitos locais

- Node.js + npm (`npm install` já configurado com `remotion`, `@remotion/cli`, `react`, `react-dom`)
- `ffmpeg` disponível no ambiente

## Status atual e próximos passos para publicar no GitHub (`[B1]`)

1. **Estrutura local pronta e versionada em Git** (`branch: main`, sem `node_modules` e sem segredos).
2. **Código-fonte original pendente:** os arquivos originais de `char/`, `ficha/`, `promo/` e `carrosseis/` não estavam nesta pasta (segundo `00-resumo-e-plano.md`, ficaram no container efêmero `/home/claude/`). Caso exista backup local ou no Google Drive, copiar os arquivos para as pastas correspondentes acima; caso contrário, confirmar se devemos reconstruir os templates em Remotion/HTML do zero.
3. **Repositório remoto pendente:** `rlwgoes/offplaykids-studio` retornou `404 Not Found` via GitHub App (não criado ou privado sem permissão concedida ao OpenBot).

### Como concluir o push no GitHub

1. Crie o repositório privado `rlwgoes/offplaykids-studio` no GitHub (sem inicializar README) e autorize-o no OpenBot em **Marketplace > Apps > GitHub > Choose repositories**.
2. Na pasta `/data/OpenBot/Shared/offplay/studio`, conecte o remoto e envie a branch `main`:

```bash
git remote add origin https://github.com/rlwgoes/offplaykids-studio.git
git push -u origin main
```
