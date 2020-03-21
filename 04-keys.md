# 04. Chaves e sub componentes com chaves

## Adicionar a propriedade key ao componente que é item

editar o arquivo `src\App.js`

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
    const tasks_list = list.map((item) => <ListItem key={item.id} item={item} />)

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

**observação**: ver tutorial as seções **Chaves** e **Extraindo Componentes com Chaves**

## Organizar o código em componentes/arquivos
adicionar o arquivo `src/components/List/ItemList.js`
```jsx
import React, {Component} from 'react';

class ListItem extends Component {
  constructor (props) {
    super (props);
    this.state = {...props.item};
  }

  doneClick = event => {
    console.debug ('chegou o click');
    this.setState ({done: true}, () => console.info (this.state));
  };

  render () {
    const {title, done} = this.state;
    if (done) return <li>FEITO {title}</li>;
    else
      return (
        <li onClick={this.doneClick}>
          {title}
        </li>
      );
  }
}

export default ListItem;

```

adicionar o arquivo `src/components/List/List.js`
```jsx
import React, {Component} from 'react';

import ListItem from './ListItem';

class List extends Component {
  render () {
    const {list} = this.props;
    const tasks_list = list.map (item => (
      <ListItem key={item.id} item={item} />
    ));

    return <ul>{tasks_list}</ul>;
  }
}

export default List;

```

adicionar o arquivo `src/components/List/index.js`
```jsx
import List from './List';
import ListItem from './ListItem';

export {List, ListItem};

```

editar o arquivo `src/App.js`
```jsx
import React from 'react';

import {List} from './components/List';

let tasks = [
  {id: 1, title: 'fazer a vídeo aula', done: true},
  {id: 2, title: 'publicar a vídeo aula', done: false},
  {id: 3, title: 'notificar os alunos', done: false},
  {id: 4, title: 'corrigir avaliações e dar notas', done: false},
  {id: 5, title: 'publicar notas', done: false},
];

function App () {
  return (
    <div>
      <List list={tasks} />
    </div>
  );
}

export default App;

```

