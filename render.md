# 2. Renderizando múltiplos componentes

## Criar aplicativo react
```bash
~/minora$ pnpx create-react-app tarefas
Packages: +99
++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++
Resolving: total 99, reused 99, downloaded 0, done

/home/minora/.npm/_npx/13670/pnpm-global/3:
+ create-react-app 3.4.0

Creating a new React app in /home/minora/tarefas.

Installing packages. This might take a couple of minutes.
Installing react, react-dom, and react-scripts with cra-template...

yarn add v1.22.0
...

success Uninstalled packages.
Done in 4.82s.

Created git commit.

Success! Created tarefas at /home/minora/tarefas
Inside that directory, you can run several commands:

  yarn start
    Starts the development server.

  yarn build
    Bundles the app into static files for production.

  yarn test
    Starts the test runner.

  yarn eject
    Removes this tool and copies build dependencies, configuration files
    and scripts into the app directory. If you do this, you can’t go back!

We suggest that you begin by typing:

  cd tarefas
  yarn start

Happy hacking!

~/minora$ 
```

## Executando o aplictivo
```bash
~/minora$ cd tarefas && vscode . && pnpm start
...
Compiled successfully!

You can now view tarefas in the browser.

  Local:            http://localhost:3000
  On Your Network:  http://10.26.1.205:3000

Note that the development build is not optimized.
To create a production build, use yarn build.
``` 

## editar o arquivo App.js
- adicionar uma lista de tarefas
- adicionar ul e li para adicionar lista de tarefas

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
  const list = tasks.map( (item) => <li>{item.title}</li> )
  return (
    <div>
      <ul>{list}</ul>
    </div>
  );
}

export default App;

```