## Referencias

https://github.com/FunFic/editor

https://github.com/processing/p5.js-web-editor

### abrir full screen em segunda tela

https://github.com/electron/electron/issues/4877

### js interpreter

https://www.npmjs.com/package/js-interpreter

## Editores

vamoss
https://ace.c9.io/

pj5 editor usa esse
https://uiwjs.github.io/react-codemirror/

vscode usa esse
https://microsoft.github.io/monaco-editor/

## d3js

https://observablehq.com/@d3/radial-tree

https://observablehq.com/@d3/force-directed-graph

## Roadmap

por isso eu colocaria as coisas na seguinte prioridade de funções:

1 - Editor que atualiza uma arte
2 - Salvar e Abrir os codigos numa lista
3 - Abrir codigos na visualização de constelação

## flows

- app boot

  - estado inicial
    - sem estado ainda? estado default
    - carrega estado

- muda código

  - edita codigo no editor
  - roda resultado no viewer

- salvar codigo

  - cria pasta com arquivo da sketch e metadata

- ver arvore das sketches criadas

  - script pra criar os dados para a arvore a partir da metadata dos arquivos

- ui bonitinha

  - ver quais paginas vai ter
  - definir side bar
  - desenhar icones
  - mensagens de erro

- compilador do código

  - validar codigo
  - escrever testes básico (tem que ter setuo e draw functions)
