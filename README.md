# NextCent

Estrutura base de uma landing page ("NextCent") em HTML, CSS e JavaScript puros, dividida em seções independentes para que cada parte seja desenvolvida separadamente. Neste momento é um esqueleto: a seção de registro (modal de demonstração) está implementada e as demais seções ainda são marcadores a preencher.

## Como funciona

O `index.html` contém apenas contêineres vazios (`navbar`, `banner`, `clientes`, `comunidade`, `features`, `depoimento`, `blog`, `preco`, `registre` e `footer`). Em `js/main.js`, após `DOMContentLoaded`:

1. `js/loadComponents.js` busca cada `components/<seção>.html` com `fetch` e injeta o HTML no contêiner correspondente;
2. cada módulo `js/<seção>.js` expõe uma função `init...()` que é executada em seguida (erros em uma seção são tratados individualmente).

Cada seção tem seu HTML em `components/`, seu CSS em `css/` (todos importados por `css/global.css`) e seu JavaScript em `js/`.

## Estado das seções

| Seção | Estado |
|---|---|
| `registre` | Implementada: modal "Solicite uma demonstração gratuita" com formulário (empresa, e-mail, celular, mensagem e autorização), aberto por elementos com a classe `.btn-registre` e fechado pelo botão de fechar |
| `navbar`, `banner`, `clientes`, `comunidade`, `features`, `depoimento`, `blog`, `preco`, `footer` | Esqueleto: componente com o comentário `RESPONSÁVEL: <seção>`, CSS e JS vazios ou com marcadores |

O botão "Registre agora" que abre o modal está comentado em `components/registre.html`. O formulário não envia os dados a nenhum servidor.

As pastas `assets/icons`, `assets/images` e `assets/logos` têm uma subpasta por seção, cada uma com um arquivo `.txt` indicando o material esperado.

## Estrutura

```text
.
├── index.html
├── components/   # HTML de cada seção
├── css/          # global.css (importa os demais) e um CSS por seção
├── js/           # main.js, loadComponents.js e um módulo por seção
└── assets/       # icons, images e logos, por seção
```

## Como executar

Como os componentes são carregados com `fetch` e módulos ES, a página precisa ser servida por HTTP (abrir o arquivo diretamente no navegador não funciona). Por exemplo:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5, CSS3 e JavaScript (módulos ES), sem dependências nem etapa de build.

## Licença

[MIT](LICENSE).
