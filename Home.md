# Reduxのコード解説

Reduxを使用したサンプルコードを用いて、実行流れと一緒に解説します。

## 準備

- 基本的なReactのコードは解説しませんので、多少読める必要があります。
- 解説順番の関係でReduxの用語が詳しい説明なしに使われている場合があります。その時は大体の理解で読み流すか、[ここ](https://qiita.com/mgoldchild/items/5be49ea49ebc2e4d9c55)を簡単な用語集として使っても良いです。
- [サンプルコード](https://github.com/NAKKA-K/learn-react-redux)を見れる状態にしておいてください。

## 事前説明

このサンプルコードは**webpack**を使用しています。**webpack**とは、簡潔言うと、複数のファイルを１つにまとめてくれるものです。  
今回のサンプルでは`src/index.jsx`を起点として、`import`で参照されているファイルやその先から参照されるファイルなどが`bundle.js`という1つのファイルにまとめられk`dist/`以下に配置されるようになっています。  
もっと詳しい設定が見たい場合は`webpack.config.js`を見てください。

`index.html`では`<script src="./dist/bundle.js"></script>`というように、webpackで生成した`bundle.js`を読み込んでいます。なので`index.html`では`src/index.jsx`からアクセスされているファイル群の全てを読み込んでいるのと同じ状態になっています。

ここから説明する**React**、**Redux**のコード全ては`src/`以下に格納されており、`src/index.jsx`を起点として実行されます。

このサンプルコードは簡易的な**ToDoリスト**になっています。  
ではここから**本題のReduxの説明**を始めていきます。

## index.jsx

まずindex.jsxの先頭に大量のimport文がありますね。全部完全に理解する必要はありませんが、順番に説明していきましょう。

```js
// index.jsx
import * as React from "react";
import { render } from "react-dom";
import { Provider } from "react-redux";
import { createStore, applyMiddleware } from "redux";
import thunkMiddleware from "redux-thunk";
import { composeWithDevTools } from "redux-devtools-extension";

import { loadTodos } from "./actions";
import { rootReducer } from "./reducers";
import { App } from "./components/App";

const store = createStore(
    rootReducer,
    composeWithDevTools(applyMiddleware(thunkMiddleware))
);

const view = (
    <Provider store={store}>
        <App />
    </Provider>
);
render(view, document.getElementById("root"));

store.dispatch(loadTodos())
```

---
まず分からないのは12行目にある`createStore`ですね。  
この関数はReduxの仕組み上で重要な**store**を生成する関数です。storeはReduxの仕組み上で1つのみ絶対に生成する必要があるものです。  
使い方は`createStore(reducer, [stateの初期化値], 機能強化関数)`のように使えます。第2引数、第3引数は省略できます。今回は第2引数を省略しています。

```js
// index.jsx
const store = createStore(
    rootReducer, // <- 外部ファイルで定義されているreducer
    composeWithDevTools(applyMiddleware(thunkMiddleware))
);

// こういう書き方もできます
const store = createStore(
    rootReducer,
    initialState,
    composeWithDevTools(applyMiddleware(thunkMiddleware))
)
```

`rootReducer`とは、9行目の`import { rootReducer } from "./reducers";`で読み込んでいる`function rootReducer`のことです。

```js
// reducer.js
export function rootReducer(state = { isLoading: false, tasks: [] }, action) { ... }
```

`thunkMiddleware`とは**action**の中で非同期関数を実行できるようにするためのミドルウェアです。それを適応するためには`applyMiddleware`という関数で包む必要がある。  
`applyMiddleware`では**dispatch**関数をラッピングし、Actionがreducerに到達する前にミドルウェアがキャッチできるようにするものです。  
その前にある`composeWithDevTools`というのは少し特殊で`ReduxDevTool`というChromeの拡張プラグインを使うためのものです。これを使うとブラウザ上でReduxの内部の流れをデバックトレースできるという便利なものです。  
コードの意味はDevToolミドルウェアを`thunkMiddleware`の外側にくっつけるという意味になっています。

```js
// index.jsx
const store = createStore(
    rootReducer,
    composeWithDevTools(applyMiddleware(thunkMiddleware)) // <- 機能強化関数(enhancer)
);
```

[ReduxDevTool](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)

---

次に17~22行目である以下の部分です。  
まず**Provider**とは`connect()`されたコンポーネントの呼び出しで、Reduxの**store**を使用できるようにするものです。  
現時点ではよく分からない単語などが出てきますが、とりあえずReduxの仕組みにstoreを載せる仕組みだと大まかに理解して先に進みましょう。  
`const view`は単純にReactのコンポーネントです。`components/App.jsx`内の`App`コンポーネントを内部に埋め込んでいます。  
`view`コンポーネントの定義後、HTML要素の`<div id="root"></div>`に対して`view`コンポーネントを描画しています。

```js
// index.jsx
const view = (
    <Provider store={store}>
        <App />
    </Provider>
);
render(view, document.getElementById("root"));
```

---

一番最後に書かれているコードの説明です。  
`store`というのは先ほど`createStore()`で生成した変数です。`dispatch()`には**ActionCreator**を引数として実行します。  
今回は`actions.js`で定義した、`const loadTodos`を実行しています。  

- **Action**とはActionの識別子(`type: ""`)と任意の値で構成されたJavaScriptオブジェクトです。  
- **ActionCreator**とはActionを返す関数で**dispatcher**とも呼びます。

dispatchされたActionは**Reducer**に渡されます。ここでいうReducerとは`createStore()`に渡した`rootReducer`のことです。  
`loadTodos` ActionCreatorはそのままActionを返しませんので少し特殊な関数になっています。これが`thunkMiddleware`を追加したことによって書ける書き方です。

```js
// index.jsx
store.dispatch(loadTodos())
```

```js
// actions.js
export const setTasks = tasks => ({ type: "SET_TASKS", tasks });
export const addTask = title => ({ type: "ADD_TASK", title });

export const loading = () => ({ type: "LOADING" });
export const loaded = () => ({ type: "LOADED" });

export const loadTodos = () => dispatch => {
    dispatch(loading()); // ネットワーク通信をするため、ロードflagを立てる
    setTimeout(() => {
        fetch("http://192.168.33.10:8080/todos.json")
            .then(res => res.json())
            .then(json => {
                dispatch(setTasks(json.tasks)); // APIから取得したTodosをセットする
                dispatch(loaded()); // ロード終了
            })
            // eslint-disable-next-line
            .catch(console.error);
    }, 3000);
};
```

まず最初に`dispatch(loading());`で別のActionCreatorをdispatchしています。  
これにより`type: "LOADING"`のActionがReducerに渡されロード中flagが立ちます。

その後、APIからtodoの一覧を取得します。今回はテスト用データをローカルファイルとして用意しているため、`setTimeout`で*わざと3秒間の遅延をさせています*。  
取得したjsonは`{ "tasks": [ ... ] }`という構成になっているので、`json.tasks`を`setTasks` ActionCreatorに渡し、dispatchします。これによりstoreにtasksが追加されました。  
ロードが終了したので、`loaded` ActionCreatorをdispatchしています。

次はここで何度も出てきたReducerの中身を解説していこうと思います。

## reducer.js

`rootReducer(state, action)`ではstate引数の初期値を指定しています。  dispatchによって渡されるActionは、`rootReducer()`の第2引数に渡されます。  
関数内ではActionの識別子を元に処理を分岐しています。先ほど実行した`"LOADING"`や`"SET_TASKS"`、`"LOADED"`などがありますね。  
ここで返されたJavaScriptオブジェクトは**storeに渡され、stateが更新されます**。

`...state`というのはJavaScriptオブジェクト(`{ }`)であるstateを展開するというスプレッド演算子という記法です。  
もし`{ state, tasks: action.tasks }`と書いてしまった場合、`{ { isLoading: false, tasks: [] }, tasks: [ ~ ]}`という形式になってしまいます。  
スプレッド演算子で展開すると、`{ isLoading: false, tasks: [], tasks: [ ~ ]}`という形式になり、同じkeyである`tasks`は後ろの値で上書きされます。

簡単に言うと、今までのstateの構造は壊さずに一部だけ更新している、ということですね。

※注: `let lastId = 2;`というコードですが、ちゃんと書くのが面倒だったため書いた簡易的なものです。これが今の**Tasksの最大数**だと仮定してください。


```js
let lastId = 2;

export function rootReducer(state = { isLoading: false, tasks: [] }, action) {
    switch (action.type) {
        case "SET_TASKS":
            return { ...state, tasks: action.tasks };
        case "ADD_TASK":
            return {
                ...state,
                tasks: [...state.tasks, { id: lastId++, title: action.title }]
            };
        case "LOADING":
            return { ...state, isLoading: true };
        case "LOADED":
            return { ...state, isLoading: false };
    }
    return state;
}
```

### 展開の細かい説明

`ADD_TAKS`は少し特殊な書き方になっていますが、よく見て展開してみれば同じように解釈できます。
```js
{ ...state, tasks: [
    ...state.tasks,
    { id: lastId++, title: action.title }
] }
```

上を展開すると、下のようになります。

```js
{ isLoading: false, tasks: [
    { タスク1 },
    { タスク2 },
    { id: 次のタスクID,
      title: Actionによって渡されてた追加タスクのtitle }
] }
```

## components/App.jsx

## container

## components/{NewTodoItem.jsx, TodoItemList.jsx}