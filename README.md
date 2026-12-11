# AtomicDesign

Atomic Design の考え方でコンポーネントを分割する練習として作成した React の学習用アプリです。
TOP ページで「管理者」か「一般」を選ぶと、その立場でユーザー一覧ページに移動します。

## 機能

- TOP ページで管理者ユーザー / 一般ユーザーを選択
- ユーザー一覧をカードのグリッドで表示（ダミーデータ 10 件）
- 管理者ユーザーのときだけ、カードに「編集」リンクを表示
- 検索入力欄とボタン（見た目のみ）

## 学んだこと

- Atomic Design（atoms / molecules / organisms / templates / pages）によるコンポーネントの階層分け
- styled-components で共通ボタン（BaseButton）を継承して Primary / Secondary を作る方法
- ページごとにレイアウト（ヘッダー＋フッター / ヘッダーのみ）を切り替える templates の使い方
- Context API（`createContext` / `useContext`）でログイン中ユーザーの情報をアプリ全体で共有
- React Router v5 によるページ遷移（`useHistory`）

## 使用技術

- React 19
- React Router v5
- styled-components
- Create React App（react-scripts）
- CodeSandbox で作成

## 構成

```
src/
├── App.js                       UserProvider と Router をまとめる
├── router/Router.jsx            ルーティング
├── providers/UserProvider.jsx   ユーザー情報の Context
└── component/
    ├── atoms/                   ボタン・入力欄・カード・ヘッダー/フッター
    ├── molecules/               検索入力、アイコン＋名前
    ├── organisms/               ユーザーカード
    ├── templates/               DefaultLayout / HeaderOnly
    └── pages/                   Top / Users
```

## 使い方

```bash
npm install
npm start
```

ブラウザで `http://localhost:3000/` を開きます。
