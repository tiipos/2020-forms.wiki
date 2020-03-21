# 03. Componente de lista básico

## Transformar as tags html em componentes react
```jsx
import React from 'react';

let tasks = [
  { id: 1, title: "fazer a vídeo aula", done: true },
  { id: 2, title: "publicar a vídeo aula", done: false },
  { id: 3, title: "notificar os alunos", done: false },
  { id: 4, title: "corrigir avaliações e dar notas", done: false },
  { id: 5, title: "publicar notas", done: false },
]

class List extends React.Component {
  render() {
    const { list } = this.props;
    const tasks_list = list.map((item) => <li>
      {item.title}
    </li>)
    return (<ul>{tasks_list}</ul>);
  }
}

function App() {
  return (
    <div>
      <List list={tasks} />
    </div>
  );
}

export default App;

```


## Adicionar a renderização condicional
```jsx
import React from 'react';

let tasks = [
  { id: 1, title: "fazer a vídeo aula", done: true },
  { id: 2, title: "publicar a vídeo aula", done: false },
  { id: 3, title: "notificar os alunos", done: false },
  { id: 4, title: "corrigir avaliações e dar notas", done: false },
  { id: 5, title: "publicar notas", done: false },
]

class List extends React.Component {
  render() {
    const { list } = this.props;
    const tasks_list = list.map((item) => <li>
      {item.done ? "FEITO " : ""}
      {item.title}
    </li>)
    return (<ul>{tasks_list}</ul>);
  }
}

function App() {
  return (
    <div>
      <List list={tasks} />
    </div>
  );
}

export default App;

```


## Adicionar (primeira tentativa) a ação click para conlcuir tarefa
```jsx
import React from 'react';

let tasks = [
  { id: 1, title: "fazer a vídeo aula", done: true },
  { id: 2, title: "publicar a vídeo aula", done: false },
  { id: 3, title: "notificar os alunos", done: false },
  { id: 4, title: "corrigir avaliações e dar notas", done: false },
  { id: 5, title: "publicar notas", done: false },
]

class List extends React.Component {
  render() {
    const { list } = this.props;
    const tasks_list = list.map((item) => <li onClick={(e) => item.done = true}>
      {item.done ? "FEITO " : ""}
      {item.title}
    </li>)
    return (<ul>{tasks_list}</ul>);
  }
}

function App() {
  return (
    <div>
      <List list={tasks} />
    </div>
  );
}

export default App;

```
**observação**: não sabe se executou ou não o click


## Adicionar (segunda tentativa) a ação click para conlcuir tarefa
```jsx
import React from 'react';

let tasks = [
  { id: 1, title: "fazer a vídeo aula", done: true },
  { id: 2, title: "publicar a vídeo aula", done: false },
  { id: 3, title: "notificar os alunos", done: false },
  { id: 4, title: "corrigir avaliações e dar notas", done: false },
  { id: 5, title: "publicar notas", done: false },
]

class List extends React.Component {
  doneClick = (event, item) => {
    console.debug("chegou o click");
    item.done = true;
    console.info(item);
  }

  render() {
    const { list } = this.props;
    const tasks_list = list.map((item) => <li onClick={(e) => this.doneClick(e, item)}>
      {item.done ? "FEITO " : ""}
      {item.title}
    </li>)
    return (<ul>{tasks_list}</ul>);
  }
}

function App() {
  return (
    <div>
      <List list={tasks} />
    </div>
  );
}

export default App;

```
**observação**: foi clicado, foi modificado o valor do dado e NÃO foi atualizado a UI.


##  Adicionar (terceira tentativa) a ação click para conlcuir tarefa
```jsx
import React from 'react';

let tasks = [
  { id: 1, title: "fazer a vídeo aula", done: true },
  { id: 2, title: "publicar a vídeo aula", done: false },
  { id: 3, title: "notificar os alunos", done: false },
  { id: 4, title: "corrigir avaliações e dar notas", done: false },
  { id: 5, title: "publicar notas", done: false },
]

class ListItem extends React.Component { 
  constructor(props) {
    super(props);
    this.state = {...props.item}
  }

  doneClick = (event) => {
    console.debug("chegou o click");
    this.setState({ done: true }, () => console.info(this.state));
  }

  render() {
    const { title, done } = this.state;
    if (done) 
      return (<li>FEITO {title}</li>);
    else
      return (<li onClick={this.doneClick}>
        {title}
      </li>)
  }
}

class List extends React.Component {

  render() {
    const { list } = this.props;
    const tasks_list = list.map((item) => <ListItem item={item} />)

    return (<ul>{tasks_list}</ul>);
  }
}

function App() {
  return (
    <div>
      <List list={tasks} />
    </div>
  );
}

export default App;

```

**observação**: foi clicado, foi modificado o valor do dado, foi atualizado a UI e NÃO foi atualizado o dado original.
