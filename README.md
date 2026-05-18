# 2OU4 Site

Site institucional e portfolio para **2OU4 - Dyógenes Chaves Atelier**, empresa paraibana dedicada a projetos de produção cultural, curadoria, museografia, moda, design têxtil, artes visuais e intercâmbios culturais.

Versão publicada: <https://niccpizza.github.io/2ou4-site/>

## Sobre o projeto

O site apresenta o atelier, sua equipe colaboradora, áreas de atuação, projetos selecionados, trajetória, arquivo visual, parceiros e informações de contato.

Este repositório guarda a versão estática do site, construída com HTML e CSS simples para facilitar manutenção, revisão de textos e publicação pelo GitHub Pages.

## Estrutura

- `index.html`: conteúdo principal da página.
- `src/styles.css`: estilos, layout responsivo e ajustes visuais.
- `assets/images/`: imagens finais usadas no site.
- `assets/images/source-dyo-portfolio/`: pasta local ignorada pelo Git, usada como fonte de imagens brutas.
- `content/`: documentos locais de revisão de texto, quando existirem.

## Preview local

Na pasta do projeto, rode:

```bash
python3 -m http.server 5173
```

Depois abra:

```text
http://localhost:5173/
```

## Publicação

O site é publicado pelo GitHub Pages a partir da branch `main`.

Fluxo básico:

```bash
git add .
git commit -m "Descreva a alteração"
git push origin main
```

Depois do push, o GitHub Pages pode levar alguns minutos para atualizar a URL pública.
