# Gerador Entropia

<!-- site-links -->
> **[Guia no blog: como criar uma senha forte](https://rodrigodionizio.com.br/como-criar-uma-senha-forte-em-5-passos-com-gerador-gratis/)** · Autor: [Rodrigo Dionízio](https://rodrigodionizio.com.br) — sites, sistemas, redes e automação para pequenos negócios.


Gerador de senhas fortes 100% client-side: HTML, CSS e JavaScript puros, sem dependências, sem build e sem backend.

- Sorteio com `crypto.getRandomValues` e amostragem por rejeição (sem viés de módulo)
- Entropia real em bits (`comprimento × log₂(alfabeto)`) e estimativa de quebra em ataque offline
- Opções de conjuntos de caracteres, exclusão de caracteres ambíguos e exigência de um caractere por conjunto
- Temas claro e escuro automáticos
- Nenhuma senha é enviada, registrada ou armazenada

## Publicar no GitHub Pages

1. Crie um repositório público (ex.: `gerador-entropia`).
2. Envie o `index.html` para a raiz da branch `main`.
3. Em **Settings → Pages**, defina *Source* como **Deploy from a branch**, branch `main` e pasta `/ (root)`.
4. Em cerca de um minuto o site fica disponível em `https://<usuário>.github.io/<repositório>/`.

```bash
git init
git add index.html README.md
git commit -m "feat: gerador de senhas com medição de entropia"
git branch -M main
git remote add origin git@github.com:<usuário>/gerador-entropia.git
git push -u origin main
```

## Uso offline

O arquivo funciona aberto diretamente do disco (`file://`). A única requisição externa é a folha de estilo do Google Fonts; sem rede, a página cai para as fontes do sistema sem perda de funcionalidade.

## Licença

MIT.
