# CheckVTR-Site

Apresentação interativa sobre o uso dos serviços AWS no CheckVTR. Os 11 slides acompanham uma vistoria fictícia, do envio da foto à publicação da atividade no feed do batalhão.

[Abrir a apresentação](https://lucasmotareis.github.io/CheckVTR-Site/)

## Como editar

- Abra `index.html` no navegador para testar o site localmente.
- No código de `index.html`, procure `const deck` para editar títulos, explicações, etapas e notas. A capa fica no bloco `<section class="slide cover">`. As telas da simulação final estão em `const demoOutput`.
- Para alterar a paleta, edite as variáveis em `:root`. O arquivo contém o CSS, o JavaScript e as fontes da apresentação.
- Abra um pull request com as alterações. O GitHub Pages publica os arquivos da raiz da branch `main` depois que as mudanças chegam a ela.

Na apresentação, use as setas para avançar e voltar, **F** para tela cheia e **N** para as notas do apresentador.
