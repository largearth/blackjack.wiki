<img src="https://github.com/daxchx/blackjack/assets/149696768/7cd11cd6-fe3f-4cca-9d55-08ef5efaddee" />

## 概要

ブレックジャックで遊びたい...。
そんな時に、アプリのインストールなどは不要、webブラウザでURLにアクセスしてサクッとプレイ！

このゲームは１人で遊ぶゲームになっています。
ブラックジャックでは、ディーラーとあなた以外にも2名のCPUがゲームに参加します。

チップをベットし、ディーラーとの勝負に勝てば、別途したチップに応じた報酬を獲得。ゲームオーバーした時点で所持しているチップが一番多いプレイヤーの勝利となります。

## 始め方

### （1）URLにアクセスする
https://blackjack-neon-nine.vercel.app/

### （2）プレイするラウンド数を選択する

<img src="https://github.com/daxchx/blackjack/assets/149696768/5c5255fa-cbda-46fa-aad8-40992ad2646b" />

### （3）「はじめる」ボタンをクリックしてゲームを開始

<img src="https://github.com/daxchx/blackjack/assets/149696768/7760f697-4f5a-4c33-ba29-27211ade5750" />

## シーンの説明

### ゲームスタート

このブラックジャックでは、ラウンド制を採用しています。
お好みのラウンド数を指定してゲームをはじめましょう！
指定したラウンド数に達するとゲームオーバーとなり、その時点でチップを一番持っているプレイヤーがゲームの勝者となります。

### ベット

各プレイヤーはベット額を指定します。
コンピュータは「5, 20, 50, 100」の中からランダムでベット額を選択します。
あなたの順番が来ると、ベット額を選択するオーバーレイが表示されるので、そちらからベット額を確定させてください。

### アクション

全プレイヤーは手札のカード状況に応じてアクションを選択します。
コンピュータは「stand, hit」のどちらかをカードの合計値に応じてアクションを選択します。
あなたは、カードの状況を確認して「surrender, stand, hit, double」の中から最適なアクションを選択してください。

### ラウンド終了

指定したラウンド数に達したら、最終的なチップの獲得状況をランキング形式で表示します。
また、各ラウンドにプレイヤーが行った動作の履歴（ベット額、アクション、獲得チップ額）も表示します。

### ゲーム終了

指定したラウンド数に達したら、最終的なチップの獲得状況をランキング形式で表示します。
また、各ラウンドにプレイヤーが行った動作の履歴（ベット額、アクション、獲得チップ額）も表示します。

## プレイヤーの説明

### ステータス

<table>
<tr>
  <td>betting</td>
  <td>ベットが完了していない状態</td>
</tr>
<tr>
  <td>bet</td>
  <td>ベットが完了した状態</td>
</tr>
<tr>
  <td>surrender</td>
  <td>降参する</td>
</tr>
<tr>
  <td>stand</td>
  <td>手札を確定させ、ディーラーに勝負を挑む状態</td>
</tr>
<tr>
  <td>double</td>
  <td>ベット額を2倍にしてカードを1枚引き、ディーラーに勝負を挑む状態</td>
</tr>
<tr>
  <td>bust</td>
  <td>手札の合計値が21を超えている状態</td>
</tr>
</table>

### アクション

<table>
<tr>
  <td>surrender</td>
  <td>カードを一枚追加</td>
</tr>
<tr>
  <td>stand</td>
  <td>手札の合計値が17以上21以下で確定させる場合</td>
</tr>
<tr>
  <td>hit</td>
  <td>カードを一枚追加</td>
</tr>
<tr>
  <td>double</td>
  <td>カードを一枚追加</td>
</tr>
</table>

## ディーラーの説明

### ステータス

<table>
<tr>
  <td>waitingForBets</td>
  <td>全プレイヤーのベットが完了するまで待機している状態</td>
</tr>
<tr>
  <td>waitingForActions</td>
  <td>全プレイヤーのアクションが完了するまで待機している状態</td>
</tr>
<tr>
  <td>stand</td>
  <td>手札のスコアが17以上で21以下の状態</td>
</tr>
<tr>
  <td>bust</td>
  <td>手札の合計値が21を超えている状態</td>
</tr>
</table>

### アクション

ディーラーは手札の合計が17以上になるまでカードを引き続けます。

<table>
<tr>
  <td>stand</td>
  <td>手札の合計値が17以上21以下で確定させる場合</td>
</tr>
<tr>
  <td>hit</td>
  <td>カードを1枚追加</td>
</tr>
</table>

## ラウンドの勝敗判定の説明

※bustしている状態ではディーラーと勝負はできません。

### dealer(stand) 1-21

- dealer < player(stand) 1-21 → return bet*1
- dealer >= player(stand) 1-21 → lost bet*1
- player(stand) ✨blackjack → return bet*1.5
- dealer < player(double) 1-21 → return bet*2
- dealer >= player(double) 1-21 → lost bet*2

### dealer(stand) ✨blackjack

- player(stand) 1-21 → lost bet*1
- player(double) 1-21 → lost bet*1
- player(stand)✨blackjack → return bet*1

### dealer(bust)

- player(stand) 1-21 → return bet*1
- player(stand)✨blackjack → return bet*1.5
- player(double) 1-21 → return bet*2

## スコアの説明

<table>
<tr>
  <th>カードの数値</th>
  <th>ブラックジャックでのスコア</th>
</tr>
<tr>
  <td>2, 3, 4 ･･･ 10</td>
  <td>2, 3, 4 ･･･ 10</td>
</tr>
<tr>
  <td>J, Q, K</td>
  <td>10</td>
</tr>
<tr>
  <td>A</td>
  <td>11または1</td>
</tr>
</table>
