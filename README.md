# Portfólio — Carlos Gonçalves

Portfólio pessoal desenvolvido com React e Vite.

## Executar

```sh
npm install
npm run dev
```

Para validar a versão de produção e o lint:

```sh
npm run build
npm run lint
```

## Publicar no GitHub Pages

O workflow do GitHub Actions compila o projeto e publica o conteúdo de `dist`
automaticamente ao enviar alterações para a branch `main`. Nas configurações do
repositório, em **Settings > Pages**, selecione **GitHub Actions** como origem
da publicação. O build usa caminhos relativos para funcionar tanto no endereço
do GitHub Pages quanto no domínio personalizado.

## Componentes

As seções do portfólio ficam em `src/components`. O hook `src/hooks/usePortfolioAnimations.js` controla as animações de rolagem e de entrada.
