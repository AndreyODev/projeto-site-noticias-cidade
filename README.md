# Projeto Site de Notícias da Cidade

Site estático multipágina de um portal de notícias fictício ("Site de notícias da cidade"), feito com HTML e CSS como exercício de layout e navegação entre páginas.

## Páginas

| Arquivo | Conteúdo |
|---|---|
| `index.html` | Página inicial: destaque, notícias recentes, mundo, entrevistas e lista de colunistas |
| `brasil.html` | Seção Brasil |
| `internacional.html` | Seção Internacional |
| `economia.html` | Seção Economia |
| `ciencia.html` | Seção Ciência |
| `saude.html` | Seção Saúde |
| `fotos.html` | Galeria de fotos |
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
