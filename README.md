# Projeto Site de Notícias da Cidade

Site estático multipágina de um portal de notícias ("Site de notícias da cidade", título usado nas páginas), feito com HTML e CSS. Parte das páginas ainda está em estágio inicial (ver tabela abaixo).

## Páginas

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Página inicial: destaque, notícias recentes, mundo, entrevistas e lista de colunistas |
| `brasil.html` | Seção Brasil, com o layout de notícias da página inicial (destaque, mundo, entrevistas) |
| `fotos.html` | Página no mesmo layout de notícias (blocos "Destaque" e "Mundo", com 6 imagens); não tem estrutura de galeria de fotos |
| `internacional.html`, `economia.html`, `ciencia.html`, `saude.html` | Incompletas: têm apenas o cabeçalho com logo e o menu de navegação, sem conteúdo |
| `nova-legislação.html` | Página de uma notícia |

O menu da página inicial leva às seções (Brasil, Ciência, Economia, Fotos, Internacional, Saúde). Alguns links, como os da lista de colunistas, estão vazios.

## Estrutura

```text
.
├── *.html         # Páginas do site
├── css/style.css  # Estilos compartilhados
└── img/           # Logo, fotos e elementos gráficos
```

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5 e CSS3.
