# Hub de Guias Práticos

Catálogo responsivo de guias práticos com busca, filtros por categoria,
ordenação, tema claro/escuro e leitura em painel.

O painel administrativo está separado em `admin.html`. Como esta versão é
estática, os guias são armazenados no `localStorage` do navegador e ficam
sincronizados entre as duas páginas abertas no mesmo domínio.

Links públicos:

- Vitrine: `index.html`
- Administração: `admin.html`

O link administrativo não aparece na vitrine. Em GitHub Pages, eles serão
acessados por URLs separadas, por exemplo `/index.html` e `/admin.html`.

## Executar localmente

Abra o arquivo `index.html` em um navegador ou use um servidor estático:

```bash
python3 -m http.server 8000
```

Depois, acesse `http://localhost:8000`.

## Publicar no GitHub Pages

1. Envie as alterações para a branch `main`.
2. Em **Settings > Pages**, selecione **Deploy from a branch**.
3. Escolha `main` e a pasta `/ (root)`.
4. Aguarde a publicação do site.