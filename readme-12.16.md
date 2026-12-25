# バリデーションの処理

ラジオボタン、チェックボックス、セレクトメニューの処理

## ファイル名

filename:　index-12.26.html

## form 要素の用意

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>

</head>

<body>

    <form action="#" method="get">
       
    </form>
</body>

</html>
```

## スタイルの追加

```html
    <style>
        * {
            box-sizing: border-box;
        }

        div {
            border: solid 1px gray;
        }
    </style>
```

- 各種のwidthのサイズは、外余白、枠線、うち余白込みのサイズに設定する。
- 本文中の　div　ブロックに枠線を付ける


## ラジオボタンを作る

```html
        <div>
            <!-- ラジオボタン 複数の名から1つを選択する -->
            <!-- name をそろえると同じグループになる。 -->
            <input type="radio" name="seibetu" id="" value="otoko">
            男性
            <br> <!-- 改行 -->

            <input type="radio" name="seibetu" id="" value="onna">
            女性
            <br>

            <input type="radio" name="seibetu" id="" value="wakaranai">
            答えたくない
        </div>
        
```

### ラジオボタンを作るときのポイント

- ラジオボタンの　name　属性には同じ名前を付ける
- ラジオボタンは複数の中から一つを選択する

### チェックボックスを作る

```html
        <div>

            <!-- チェックボックスの作り方 -->
            <!-- 
                checkbox は複数の項目の中から複数の項目を選ぶ
                お互いは関係ない -> name　は別々にする
                nameの文字を決めるのは、サーバ側でプログラムを
                作る人が指定する場合が多い。
            -->
            <input type="checkbox" name="checkboxRamen" id="">
            ラーメン
            <br>

            <input type="checkbox" name="checkboxUdon" id="">
            うどん
            <br>

        </div>
```

### プルダウンメニューを作る

```html
        <div>
            <!-- プルダウンメニューの作り方 -->
             <!-- 
                プルダウンの名前はselectタグで指定する
                選択されたものは、valueに指定されたものが入る。
             -->
            <select name="selectGakkou" id="">
                <option value="noSelect">選択してください</option>
                <option value="Tenjin">天神校</option>
                <option value="Ohashi">大橋校</option>
            </select>

        </div>
```



