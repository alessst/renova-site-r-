# Renova Espaço de Beleza — Vitrine Estática

Site institucional **One-Page** 100% estático (HTML5, CSS3 e JavaScript puro) desenvolvido como porta de entrada do Google e vitrine para o **Renova Espaço de Beleza (por Renata Bazilio)** em Francisco Morato, SP.

## Estrutura do Projeto

- `index.html`: página única com SEO local (`JSON-LD BeautySalon` e Open Graph), especialidades sem tabela de preços, vitrine de resultados com lightbox, história da marca, avaliações, localização com mapa e links diretos para WhatsApp e Instagram.
- `assets/css/style.css`: identidade visual em tons pastéis combinada ao vermelho carmim do logo **RENOVA**.
- `assets/js/main.js`: menu mobile, destaque de seção ativa no scroll, animação suave de entrada e lightbox das fotos.
- `assets/images/`: logo **RENOVA**, favicon SVG e fotos do espaço.

## Como visualizar e editar

- **Visualizar:** abra o arquivo `index.html` diretamente no navegador.
- **Editar horários ou avaliações:** procure os comentários `<!-- Ajuste o horário... -->` e `<!-- DICA: Substitua pelos textos e nomes reais... -->` dentro de `index.html`.
- **Trocar fotos:** substitua os arquivos em `assets/images/` mantendo os nomes ou atualizando o `src` no `index.html`.

## Publicação

Por ser um site estático sem backend, pode ser publicado gratuitamente no **GitHub Pages**, **Netlify**, **Vercel** ou **Cloudflare Pages** — depois basta vincular a URL publicada ao **Perfil da Empresa no Google (Google Meu Negócio)**.
