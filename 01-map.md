# 01. Entendendo a funão map em js

[tutorial MDN](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Array)

## informações
- listas (array) podem conter qualquer coisa
- vale ver os métodos de iteração:
  - entries, every, filter, find, findIndex, forEach, keys, map, reduce, reduceRight, some, values
- map( callback ) : invoca a função callback passada por argumento para cada elemento do Array e devolve um novo Array como resultado.

## hands on
```node
~/minora/tarefas$ node
Welcome to Node.js v13.8.0.
Type ".help" for more information.
> let lista = [1, 2, 3, 4]
undefined
> lista
[ 1, 2, 3, 4 ]
> let lista_dobrada = lista.map(function(item) {return item * item;})
undefined
> lista_dobrada
[ 1, 4, 9, 16 ]
> let lista_objetos = lista.map((item) => { return {id: item, value: item*item} })
undefined
> lista_objetos
[
  { id: 1, value: 1 },
  { id: 2, value: 4 },
  { id: 3, value: 9 },
  { id: 4, value: 16 }
]
> let ultima_lista = lista_objetos.map( (item) => { return {id: item.id, value: item.value/2} })
undefined
> ultima_lista
[
  { id: 1, value: 0.5 },
  { id: 2, value: 2 },
  { id: 3, value: 4.5 },
  { id: 4, value: 8 }
]

> process.exit()

~/minora/tarefas$ 
```