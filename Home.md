Ruby

- 1.to_sで文字列表示."1".to_sやtrue.to_sで文字列表示. 10.to_s(16)だと16進数表示する。
- ;　をいれることで一行に複数の命令を書くことはできる。まあ、Rubyは終末行を明示的にする必要はない。
- \ で改行して続きを書くこともできる。pythonも同じ。
- コメントは以下の範囲指定でコメント化出来はするが、IDEで一括指定するのが一般的。
  =begin
  =end
- 変数名だけを書くとエラーになる。ちゃんと何かしらの変数代入（初期化）が必要。
- 変数名はスネークケースが一般的。これもPythonと一緒か。

- [0.1 * 3.0]は丸め誤差で0.30000004になる。
　　[0.1r * 3.0r]のRationalクラスを使うと10分の3が返ってくる
　　変数に値が入っている場合は[a.rationalize * b.rationalise]

- Rubyだとnilもfalseと同じく偽になる。
```ruby
if data != nil
	'データあり'
else
	'データなし'
end
```
Rubyだと上記のような書き方ではなく以下のような書き方になる。
```ruby
if data
	'データあり'
else
	'データなし'
end
```

- RubyではReturnを使わないのが主流。しかし、nilの場合は途中で処理を抜けるとかの場合はreturnを使う。
- %記法で文字列
```ruby
# %q! ! 　ビックリマークで囲われている箇所はシングルクォーテーションで囲っているのと同じ
puts %q!He said, "Don't speak."!

# %Q! !  ビックリマークで囲われている箇所はダブルクォーテーションで囲っているのと同じ（改行文字や展開式が使える。
something = "Hello."
puts %Q!He said, "#{something}"!

# %! !  もダブルクオーテーションと一緒
```


- フォーマット指定して文字列
`sprintf('%0.3f',1.2) #=> "1.200"`
`'%0.3f' % 1.2 #=> "1.200"`

- その他文字列操作
```ruby
123.to_s #=> "123"
# 配列を連結して1つの文字列
[10, 20, 30].join #=> "102030"
# *演算子を使って文字列を繰り返す
'Hi!' * 10 #=> "Hi!Hi!Hi!Hi!Hi!Hi!Hi!Hi!Hi!Hi!"
```

- 真偽値と条件分岐。式全体の真または偽が確定すると、式の評価を終了し、最後に評価した式の値を返す。
```ruby
1 && 2 && 3 #=> 3
1 && nil && 3 #=> nil
1 && false && 3 #=> false

nil || false #=> false
false || nil #=> nil
nil || false || 2 || 3 #=> 2
```

- 演算子には優先順位の違いがある。`!``&&``||``not``and or` の優先順位
　　and や or は条件分岐ではなく制御フローで扱う。
　　「正常なユーザであれば、そのままユーザにメールを送信する」という処理の場合にand を使うといい。
```ruby
user.valid? && send_mail_to user
# SyntaxErrorになる。解釈は
# (user.valid? && sendmail_to) user
# エラーを回避する方法として、メソッド呼び出しじの引数にはちゃんと()を使えば問題ない。
# user.valid? && send_mail_to(user)

user.valid? adn send_mail_to user
# 解釈は
# (user.valid) and (send_mail_to user)
```

- unless文。ifで否定条件を書く時は、unlessを使うことができる。ただし、unlessはelsifのような条件分岐はなくelseだけ。
```ruby
status = 'error'
if status != 'ok'
	'異常あり'
end
unless status == 'ok'
	'異常あり'
end
```

- case文。defaultじゃなくてelseになるのか。
```ruby
case hoge
when 値1
	# 値１の場合の処理
else
	# どれにも一致しない場合の処理
end
```
when節に複数の値を指定して、どちらかが一致すれば処理を実行する
```ruby
country = 'アメリカ'
case country
when 'japan', '日本'
	'こんにちは'
when 'us', 'アメリカ'
	'Hello'
else
	'???'
end
```

- 三項演算子。`式 ? 真だった場合の処理 : 偽だった場合の処理` を実行する。
- デフォルト値付きのメソッド
```ruby
# システム日時やほかのメソッドの戻り値をデフォルト値に設定する。
def foo(time = Time.now, message = bar)
	puts "time: #{time}, message: #{message}"
end

def bar
	'BAR'
end
```
- ？で終わるメソッドはJavaでいうisEmpty()メソッドのようなもの
```ruby
# 空文字であればtrue,
''.empty?  #=> true
'abc'.empty? #=> false

# 引数の文字列が含まれていればtrue,
'watch'.include?('at') #=> true
'watch'.include?('in') #=> false

# 奇数ならtrue,
1.odd? #=> true
2.odd? #=> false

# 偶数ならtrue
1.even? #=> false
2.even? #=> true

# オブジェクトがNullならtrue
nil.nil? #=> true
1.nil? #=> false
'abc'.nil? #=> false
```	

- !で終わるメソッドは変数の中身を変化させる。
```ruby
a = 'ruby'
# !がなかったら、変数の中身は変化しない
a.upcase #=> "RUBY"
a        #=> 'ruby'

# !をつけると……。
a.upcase! #=> "RUBY"
a         #=> "RUBY"
```


- load
requireは1回だけしか読み込まないので、ソースを変更しても反映されない。loadを使うときは拡張子.rbは省略不可

- キャメルケースとスネークケース
  クラス名はキャメルケース
  ファイル名はスネークケース


## テスト自動化
- Rubyに標準でインストールされているMinitestフレームワークを使用する。
  `gem install minitest`
- 「test_」で始まるメソッドを探してそれを実行する。
- Minitestの検証メソッド
```ruby
# aがbと等しければパスする
assert_equal b,abc

# aが真であればパスする
assert a

# aが偽であればパスする
refute a

# その他にもいろいろ。MinitestのAPIドキュメントを参照する。
# 指定した例外が発生したテストをパスするassert_raisesメソッドなど。
```

## 配列
```ruby
a = [1,2,3]
a << 4  # 配列の最後に追加する。
```

### ブロック
繰り返し処理で配列の数を繰り返している例。Javaの初期はこういう実装だった。
```java
int numbers[] = {1,2,3,4};
int sum = 0;
for (int i = 0; i < numbers.length; i++) {
	sum += numbers[i];
}
System.out.println(sum); //=> 10	
```
J2SE5.0以降は以下の構文（拡張for）で処理できる。
```java
int numbers[] = {1,2,3,4};
int sum = 0;
for (int n: numbers) {
	sum +=n;
}
System.out.println(sum); //=> 10
```
Rubyではeachメソッドを使って繰り返し処理をする。
```ruby
numbers = [1,2,3,4]
sum = 0
numbers.each do |n|
	sum += n
end
sum #=> 10
```
#### 配列要素の削除
```ruby
a = [1,2,3,1,2,3]
# 配列から値が２の要素を削除する
a.delete(2)
a #=> [1,3,1,3]

# 配列から値が奇数の要素を削除する
b = [1,2,3,1,2,3]
b.delete_if do |n|
	n.odd?
end
b #=> [2,2]
```

#### do ... end と　｛｝
Rubyは改行を入れなくてもブロックは動作する。
```ruby
numbers = [1,2,3,4]
sum = 0
# ブロックをあえて改行せずに書く
numbers.each do |n| sum += n end
sum #=> 10
```

do ... end の代わりに{}を使うことができる。

```ruby
numbers = [1,2,3,4]
sum = 0
# ブロックをあえて改行せずに書く
numbers.each { |n| sum += n }
sum #=> 10
```

基本的には以下のような使い方をする.
- 改行を含む長いブロックを書く場合はdo ... end
- １行でコンパクトに書く時は{}

### ブロックを使う配列のメソッド

#### map(collect)
eachの次に使用頻度の高いのがmap（collect）メソッド(collectはエイリアスメソッド)
配列の各要素を10倍する場合のコード

eachメソッドの場合

```ruby
numbers = [1,2,3,4,5]
mew_numbers = []
numbers.each { |n| new_numbers << n * 10 }
new_numbers #=> [10, 20, 30, 40, 50]
```

mapメソッドの場合

```ruby
numbers = [1,2,3,4,5]
# ブロックの戻り地が新しい配列の各要素になる。
new_numbers = numbers.map { |n| n * 10}
new_numbers #=> [10, 20, 30, 40, 50]
```

#### select(find_all)reject
select(find_all)メソッド(find_allはエイリアスメソッド）は各要素の戻り値がTrueのものだけを返す
rejectメソッドは各要素の戻り値がFalseのものだけを返す

偶数の値だけを集めた配列を新たに作る
```ruby
numbers = [1,2,3,4,5,6]
# ブロックの戻り値が真になった要素だけを集める。
even_number = numbers.select { |n| n.even?}
even_number #=> [2, 4, 6]
```

3の倍数以外の値だけを集めた配列を新たに作る
```ruby
numbers = [1,2,3,4,5,6]
# 3の倍数が偽になった要素だけを集める。
non_multiples_of_three = numbers.reject { |n| n % 3 ==0}
non_multiples_of_three #=> [1, 2, 4, 5]
```

#### find(detect)
find（detect)メソッド(detectはエイリアスメソッド)は”最初”の戻り値がTrueの要素を返す
selectは合致する全ての要素だが、最初の一つだけを返すメソッド
```ruby
numbers = [1, 2, 3, 4, 5, 6]
# ブロックの戻り値が最初に真になった要素を返す
even_number = numbers.find { |n| n.even? }
even_number #=> 2
```

#### inject(reduce)
inject(reduce)メソッド（reduceはエイリアスメソッド）はたたみ込み演算を行うメソッド.

通常のeachメソッドで1から4までの値を変数sumに加算
```ruby
numbers = [1,2,3,4]
sum = 0
numbers.each { |n| sum += n }
sum #=> 10
```

injectメソッドを使う場合
```ruby
numbers = [1,2,3,4]
# injectメソッドの引数が、result変数への初期化値となる。
sum = numbers.inject(0) { |result, n| result + n}
sum #=> 10
# 文字列結合でもできる。
['Mon','Tue','Wed','Thu','Fri','Sat'].inject('Sun') { |result, s| result + s }
# => "SunMonTueWedThuFriSat"
```

#### &とシンボルで簡潔に書く
配列メソッドのスコープ内で使う変数を「&:」で省略することができる。少し上級テクニック。

```ruby
# このコードは
['ruby' , 'java', 'perl'].map { |s| s.upcase }  #=> ["RUBY","JAVA","PERL"]
# こう書き換えることができる。
['ruby' , 'java', 'perl'].map(&:upcase)  #=> ["RUBY","JAVA","PERL"]

# このコードは、
[1,2,3,4,5,6].select { |n| n.odd? }  #=> [1,3,5]
# こう書き換えることができる。
[1,2,3,4,5,6].select(&:odd?)  #=> [1,3,5]
```
ただし、条件は以下の3つ
- ブロック引数が1個だけ
- ブロック中のメソッドに引数がない
- メソッドを1回呼び出す以外の処理がない

以下のようなコードだと&:メソッドは使えない。
```ruby
# ブロック中の中でメソッドではなく演算子を使っている
[1,2,3,4,5,6].select { |n| n % 3 == 0 }

# ブロック内のメソッドで引数を渡している
[9,10,11,12].map { |n| n.to_s(16) }

# ブロックの中で複数の文を実行している
[1,2,3,4].map do |n|
  m = n * 4
  m.to_s
end
```

### 範囲（Range）
範囲を表すオブジェクトでは最後を含むか含まないかで書き方が変わる
最初の値..最後の値(最後の値を含む）
最初の値...最後の値(最後の値を含まない）


```ruby
1..5
1...5  # この場合は5は含まれないが(4.9999…)までは含まれる。
'a'..'e'
'a'...'e'

(1..5).include?(5)  #=> true
(1...5).include?(5)  #=> false
(1...5).include?(4.9)  #=> true
```

範囲オブジェクトの具体的な使用例
```ruby
a = [1,2,3,4,5]
# 2番めから4番目までの要素を取得する
a[1..3] #=> [2, 3, 4]
# 文字列の場合も同様
a = 'abcdef'
# 2文字目から4文字目までを抜き出す
a[1..3] #=> "bcd"
```

#### n以上m以下、n以上m未満の判定をする
<や>=のような記号（不等号）を使うよりも範囲オブジェクトを使用したほうがシンプルにかけたりする。

```ruby
# 不等号を使う場合
def liquid?(temperature)
	# 0度以上100度未満であれば液体、と判定したい
	0 <= temperature && temperature < 100
end
liquid?(-1) #=> false
liquid?(0)  #=> true
liquid(99)  #=> true
liquid(100) #=> false

# 範囲オブジェクトを使う場合
def liquid?(temperature)
	# 0度以上100度未満であれば液体、と判定したい
	(0...100).include?(temperature)
end
liquid?(-1) #=> false
liquid?(0)  #=> true
liquid(99)  #=> true
liquid(100) #=> false
```

#### 値が連続する配列を作成する
範囲オブジェクトで値が連続した配列を作成可能
```ruby
(1..5).to_a  #=> [1,2,3,4,5]
(1...5).to_a #=> [1,2,3,4]

('a'..'e').to_a  #=> [a,b,c,d,e]
('a'...'e').to_a  #=> [a,b,c,d]

# *を使用して複数の値を配列に展開するsplat展開もできる。
[*1..5] #=> [1,2,3,4,5]
```

#### 繰り返し処理を行う
範囲オブジェクトでの繰り返し処理

```ruby
sum = 0
# 範囲オブジェクトに対して直接eachメソッドを呼び出す
(1..4).each { |n| sum += n }
sum #=> 10
``` 
stepメソッドを呼び出すと値を増やす感覚を指定できる。
```ruby
numbers = []
# 1から10まで2つ飛ばしで繰り返し処理を行う
(1..10).step(2) { |n| numbers << n }
numbers #=> [1,3,5,7,9]
``` 

### テスト駆動開発サイクル
テスト駆動開発は以下のサイクルが基本。
- 先にテストを書いて失敗させる。
- テストがパスするような最小限のコードを書く。
- リファクタリングする。

### 配列について詳しく

#### 配列の取得方法
2つ目の要素から3つ分の要素を取得
```ruby
a = [1,2,3,4,5]
a[1,3] #=> [2,3,4]
```
values_atメソッドで取得したい要素の添字を複数指定できる。
sizeメソッド - 1 して添字を指定すれば最後の要素を取得できる。しかし、Rubyではそのまま-1などでマイナスをしていすれば最後からX番目を取得できる。
lastメソッドで最後の要素を取得できる。更に引数をしているすると最後のn個の要素を取得できる。逆のfirstメソッドもある。

#### 配列の連結
２つの配列を連結する場合、concatメソッドか+演算子を使用する。
concatメソッドは破壊的なので、基本的に+演算子を使用する。
```ruby
a = [1]
b = [2,3]
a.concat(b) #=> [1,2,3]

# aは変更される(破壊的）
a #=> [1,2,3]

# bは変更されない（変更されない)
b #=> [2,3]

# +演算子の場合
a = [1]
b = [2,3]
a + b #=> [1,2,3]
# aもbも変更されない(非破壊的)
```


#### 配列の和集合、差集合、積集合
|,-,& を使って和集合、差集合、積集合を求めることができる。
そして、元の変数は破壊しない（非破壊的）
```ruby
a = [1,2,3]
b = [3,4,5]
a | b #=> [1,2,3,4,5]
a - b #=> [1,2]
a & b #=> [3] 
```
配列よりも効率的に集合を扱えるSetクラスもある。本格的な集合演算を使う場合はSetクラスを使うのがいい。
```ruby
require 'set'

a = Set.new([1,2,3])
b = Set.new([3,4,5])
a | b #=> #<Set: {1,2,3,4,5}>
a - b #=> #<Set: {1,2}>
a & b #=> #<Set: {3}>
```

#### 多重代入でのこりの　全要素を配列として受け取る。
変数の前に*をつけることで、配列として受け取ることがきできる。
```ruby
e, f = 100, 200, 300
e #=> 100
f #=> 200
# 左辺の変数に＊をつけることで、残りの要素を配列で受け取れる。
e, *f = 100, 200, 300
e #=> 100
f #=> [200, 300]
```

#### 1つの配列を複数の引数として展開する。
```ruby
a = []
a.push(1) #=> [1]
# 2と3を一度に追加する
a.push(2,3) #=> [1,2,3]
#もし、2,3が配列になっていた場合
a = []
b = [2,3]
a.push(1) #=> [1]
# 配列をそのまま追加する（a.push([2,3])と同じ) 
a.push(b) #=> [1, [2, 3]]
```

2つの要素ではなく、1つの配列として要素が追加される。メソッドの引数に配列を渡す時、「1つの配列」ではなく、配列を展開して「複数の引数」として渡したい場合は配列の前に*を置く(splat展開)
```ruby
a = []
b = [2, 3]
a.push(1) #=> [1]
# 配列を*付きで追加する (a.push(2, 3)と同じ)
a.push(*b) #=>  [1, 2, 3]

# イメージとして、以下のような動作
a.push(*b)
↓
a.push(*[2,3])
↓
a.push(2,3)
```

#### メソッドの可変長引数
定義するメソッドに可変長引数を使いたい場合は引数の手前に*をつける。
```ruby
def greeting(*names)
	"#{names.join('と')}、こんにちは!"
end
greeting('田中さん')
greeting('田中さん', '鈴木さん')
greeting('田中さん', '鈴木さん', '佐藤さん') 
```

#### *で配列同士を非破壊的に連結する
```ruby
a = [1,2,3]

# []の中にそのまま配列を置くと、配列の配列になる。
[a] #=> [[1,2,3]]

# *付きで配列を置くと、展開されて別々の要素になる
[*a] #=> [1,2,3]

# 配列を要素として新しい配列にいれこむことができる。
a = [1,2,3]
[-1, 0, *a, 4, 5] #=> [-1, 0, 1, 2, 3, 4, 5]
# +による連結もできるが、上のほうが簡潔になる。
a = [1, 2, 3]
[-1, 0] + a + [4, 5] #=> [-1, 0, 1, 2, 3, 4, 5]
```

#### %記法で文字列の配列を簡潔に作る
```ruby
# 通常の配列作成
['apple', 'melon', 'orange']
# %wで文字列の配列を作成する。(!で囲う場合)
%w!apple melon orange!
# %wで文字列の配列を作成する(丸括弧で囲む場合）
%w(apple melon orange)
# 空白文字（スペースや改行）が連続した場合も1つの区切り文字とみなされる
%(
	apple
	melon
	orange
)
#値にスペースを含めたい場合はバックスラッシュでエスケープ
%w(big\ apple small\ melon orange)
# 式典回や改行文字(\n)、タブ文字(\t)を使いたいなら%W(大文字のW）を使うことができる。
prefix = 'This is'
%W(#{prefix}\ an\ apple small\nmelon orange)
```

#### 文字列を配列に変換
```ruby
# charsメソッドは文字列の1文字ずつを配列の要素に分解する
'Ruby'.chars #=> ["R", "u", "b", "y"]
# splitメソッドは引数で渡した区切り文字で文字列を配列に分割する
'Ruby,Java,Perl,PHP'.split(',') #=> ["Ruby", "Java", "Perl", "PHP"]
```

#### 配列に初期値を設定
```ruby
# 以下のコードは a = [] と同じ
a = Array.new

# 要素が5つの配列を作成する
a = Array.new(5)
a #=> [nil, nil, nil, nil, nil]
# 要素が5つで0を初期とする
a = Array.new(5, 0)
a #=> [0, 0, 0, 0, 0]
# 要素数が10で、1,2,3,1,2,3…と繰り返す配列
a = Array.new(10) { |n| n % 3 + 1 }
a #=> [1, 2, 3, 1, 2, 3, 1, 2, 3, 1]
```

#### 配列に第2引数を使って初期化する場合の注意
```ruby
a = Array.new(5,'default')
a #=> ['default', 'default', 'default', 'default', 'default']
# 一番目の要素を取得する
str = a[0]
str #=> 'default'
# 1番目の要素を大文字に変換する(破壊的変更)
str.upcase!
str #=> "DEFAULT"

# 配列の要素が全て大文字に変わった
a #=> ["DEFAULT", "DEFAULT", "DEFAULT", "DEFAULT", "DEFAULT"]
```
第2引数の初期化は全要素が同じオブジェクトを参照している。この問題を避けるためには、引数ではなくブロックで初期値を渡す
```ruby 
# ブロックを使って、ブロックの戻り値を初期値とする
# （ブロック引数には添字が渡されるが、ここでは使わないので、ブロック引数を省略）
a = Array.new(5) { 'default' }
a #=> ['default', 'default', 'default', 'default', 'default']
# 一番目の要素を取得する
str = a[0]
str #=> 'default'
# 1番目の要素を大文字に変換する(破壊的変更)
str.upcase!
str #=> "DEFAULT"

# 1文字目の要素だけが大文字になる。ほかは変わらない。
a #=> ['default', 'default', 'default', 'default', 'default']
```

#### ミュータブル？　イミュータブル？
ミュータブル（mutable)「変更可能な」とイミュータブル(immutable)「変更できない、不変の」
文字列（String）クラスはミュータブル。
イミュータブルな基本的クラスは以下の4つ
- 数値（IntegerクラスやFloatクラス）
- シンボル（Symbolクラス）
- true/false (TrueClassクラスとFalseClassクラス）
- nil(NilClassクラス)
文字列クラスをイミュータブルにする方法としてfreezeメソッドを使うことができる。


### ブロックについてもっと詳しく
#### 添字付きの繰り返し処理
```ruby
fruits = ['apple', 'melon', 'orange']
# ブロック引数のiには0, 1, 2 …と要素の添字が入る
fruits.each_with_index { |fruit, i| puts "#{i}: #{fruit}" }
#=> 0: apple
#   1: melon
#   2: orange
```
map メソッドの場合with_indexメソッドを使う。
```ruby
fruits = ['apple', 'melon', 'orange']
# mapとして処理しつつ、添字も受け取る
fruits.map.with_index { |fruit, i| "#{i}: #{fruit}" }
#=> ["0: apple", "1: melon", "2: orange"]
```
with_indexはmap以外のメソッドとも組み合わせられる。
```ruby
fruits = ['apple', 'orange', 'melon']
# 名前に"a"を含み、なおかつ添字が奇数である要素を削除する
ftuits.delete_if.with_index { |fruit, i| ftuit.include?('a') && i.odd? }
```
with_indexメソッドはEnumeratorクラスのインスタンスメソッド。eachメソッドやmapメソッド,delete_ifメソッドなど繰り返し処理を行うメソッドの大半はブロックを省略して呼び出すとEnumeratorオブジェクトを返すようになっている。
```ruby
fruits = ['apple', 'orange', 'melon']
# ブロックなしでメソッドを呼ぶとEnumeratorオブジェクトが返る。よってwith_indexメソッドが呼び出せる。
fruits.each      #=> #<Enumerator: ["apple", "orange", "melon"]:each>
fruits.map       #=> #<Enumerator: ["apple", "orange", "melon"]:map>
fruits.delete_if #=> #<Enumerator: ["apple", "orange", "melon"]:delete_if>
```

#### 添字を0以外の数値から開始する
添字は0から始まる。それを１や10からなどから始めるにはWith_indexに引数を渡す。
```ruby
fruits = ['apple', 'orange', 'melon']

# each で繰り返しつつ、１から始まる添字を取得する
fruits.each.with_index(1) { |fruit, i| puts "#{i}: #{fruit}" }
#=> 1: apple
#=> 2: orange
#=> 3: melon

# mapで処理しつつ、10から始まる添字を取得す
fruits.map.with_index(10) {|fruit, i| "#{i}: #{fruit}" }
=> ["10: apple", "11: orange", "12: melon"]
```

#### 配列がブロック引数に渡される場合
```ruby
dimensions = [
	# [縦、横]
	[10, 20],
	[30, 30],
	[50, 60],
]
# 面積の計算結果を格納する配列
areas = []
# ブロック引数が1個であれば、ブロック引数の値が配列になる
dimensions.each do |dimension|
	length = dimension[0]
	width = dimension[1]
	areas << length * width
end
areas #=> [200, 900, 3000]
```
上記のeachメソッドをシンプルに書く場合は以下の通り
```ruby
dimensions = [
	# [縦、横]
	[10, 20],
	[30, 30],
	[50, 60],
]
# 面積の計算結果を格納する配列
areas = []
# 配列の要素分だけブロック引数を用意すれば、各要素の値がその変数にセットされる
dimensions.each do |length, widh|
	areas << length * width
end
areas
```
each_with_index を使う場合,最初のブロック引数lengthに配列がまるごと渡されている。
```ruby
dimensions = [
	[10, 20],
	[30, 30],
	[50, 60],
]
dimenstions.each_with_index do |length, width, i|
	puts "length: #{length}, width: #{width}, i: #{i}"
end
#=> length: [10, 20], width:
# length: [30, 30], width:
# length: [50, 60], width:
```
上記の問題を解決するには、配列の要素を受け取るブロック引数を（）で囲めばOK
```ruby
dimensions = [
	[10, 20],
	[30, 30],
	[50, 60],
]
# ブロック引数を()で囲んで、配列の要素を別々の引数として受け取る
dimensions.each_with_index do |(length, width), i|
	puts "length: #{length}, width: #{width}, i: #{i}"
end
#=> length: 10, width: 20, i: 0
#   length: 30, width: 30, i: 1
#    length: 50, width: 60, i: 2
```


#### 繰り返し処理以外でも使用されるブロック
```ruby
# Sample.txtを開いて文字列を書き込む（クローズ処理は自動的に行われる)
File.open("./sample.txt", "w") do |file|
	file.puts("1行目のテキストです。")
	file.puts("2行目のテキストです。")
	file.puts("3行目のテキストです。")
end
```
ファイルのような外部リソースを扱う場合は「オープンしたら必ずクローズする」処理が必要だが、RubyのFile.openメソッドとブロックを組み合わせると、クローズ処理も一緒にやってくれる。


#### do...end と｛｝の結合度の違い
ブロックはdo..endでも｛｝でも書くことができるが、｛｝のほうが結合度が強いという点に注意が必要。

```ruby
a = [1,2,3]
# ブロックを渡さないときは指定した値がみつからないとnilが返る
a.delete(100) #=> nil

# ブロックを渡すとブロックの戻り値が指定した値が見つからないときの戻り値になる
a.delete(100) do
	'NG'
end
#=> 'NG'
a.delete 100 do
	'NG'
end
#=> 'NG'

# do...endを｛｝に置き換えて実行すると構文エラーが返ってくる
a.delete 100 { 'NG' }
#=> SyntaxError ((irb):71: syntax error, unexpected '{', expecting end-of-input)
#   a.delete 100 { 'NG' }

# 引数を（）で囲む
a.delete(100) { 'NG' }
```
引数付きメソッドを｛｝ブロックで使う場合、引数の()を使わないといけない。


#### ブロックを使うメソッドを定義する
```ruby
names = ['田中', '鈴木', '佐藤']
san_names = names.map { |name| "#{name}さん" } #=> ["田中さん", "鈴木さん", "佐藤さん"]
san_names.join('と')  #=> "田中さんと鈴木さんと佐藤さん"
# 上記の処理はメソッドチェーンが可能！(do...endブロックでも可能）
names.map { |name| "#{name}さん"}.join('と')
```

### さまざまな繰り返し処理
#### timesメソッド
配列を使わずにn回繰り返すという場合、Integerクラスのtimesメソッドを使う
```ruby
sum = 0
# 処理を5回繰り返す。nには0,1,2,3,4が入る。
5.times { |n| sum += n }
sum #=> 10
```

#### uptoメソッドdowntoメソッド
```ruby
a = []
10.upto(14) { |n| a << n}
a #=> [10, 11, 12, 13, 14]
a = []
14.downto(10) { |n| a << n}
a #=> [14, 13, 12, 11, 10]
```

#### stepメソッド
```ruby
a = []
# 第2引数をマイナスにすればその数だけ減らせる。
1.step(10,2) { |n| a << n}
a #=> [1, 3, 5, 7, 9]
```

#### whileとuntil
whileの書き方はずっとしたの書き方しかできないと思ってたけど、いろいろと書けるのか。
while 条件式（真であれば実行）
	繰り返したい処理
end

```ruby
a = []
while a.size < 5
	a << 1
end
a #=>[1, 1, 1, 1, 1]
```
条件式の後ろにdoを入れて1行で書く
```ruby
a = []
while a.size < 5 do	a << 1 end
a #=>[1, 1, 1, 1, 1]
```
1行で書くなら、修飾子としてwhile文を後ろにおいたほうがスッキリ。
```ruby
a = []
a << 1 while a.size < 5 
a #=>[1, 1, 1, 1, 1]
```
どんな条件でも最低は1回実行したい場合、begin ... end で囲んでwhileを修飾子として書く。
```ruby
a = []
while false
	# このコードは常に条件が偽なので、実行されない。
	a << 1
end
a #=>[]

# begin ... end で囲むとどんな条件でも最低1回は実行される
begin
	a << 1
end while false
a #=> [1]
```

#### for文
for文とeach文の違い。for文の中で作成したローカル変数がfor文の外でも使えるという違いがある。
```ruby
numbers = [1, 2, 3, 4]
sum = 0
numbers.each do |n|
  sum_value = n.even? ? n * 10 : n
  sum += sum_value
end
# ブロック引数やブロック内で作成した変数はブロックの外では参照できない
n          #=>NameError (undefined local variable or method `sum_value' for main:Object)
sum_value  #=>NameError (undefined local variable or method `sum_value' for main:Object)

sum = 0
for n in numbers
  sum_value = n.even? ? n* 10 : n
  sum += sum_value
end
# for文のなかで作成された変数はfor文の外でも参照できる
n         #=>4
sum_value #=> 40
```

#### break
breakって、if文の中とかに入れて書くイメージだったが、修飾子としてif文を書けると。
```ruby
# shuffle メソッドで配列の要素をランダムに並び替える
numbers = [1, 2, 3, 4, 5].shuffle
numbers.each do |n|
  puts n
  # 5が出たら繰り返しを脱する
  break if n == 5
end
```

#### throwとcatch
rubyでのthrowとcatchは、例外処理とは無関係！Rubyではraiseとrescueが例外処理！
```ruby
fruits = ['apple', 'melon', 'orange']
numbers = [1, 2, 3]
catch :done do
	fruits.shuffle.each do |fruit|
		numbers.shuffle.each do |n|
			puts "#{fruit}, #{n}"
			if fruit == 'orange' && n == 3
				# すべての繰り返し処理を脱出する
				throw :done  # catchで指定したタグと一致してないと、UncaughtThrowErrorが発生する
			end
		end
	end
end

```

breakやthrowの第2引数を渡すと、for文やcatchメソッドの戻り値になる。
```ruby
ret =
	catch :done do
		throw :done
	end
ret #=> nil

ret =
	catch :done do
		throw :done, 123
	end
ret #=> 123

```

#### next
繰り返しを中断して次の処理に進める
```ruby
numbers = [1,2,3,4,5]
numbers.each do |n|
	# 偶数であれば中断して次の繰り返し処理に進む
	next if n.even?
	puts n
end	
#=> 1
#   3
#   5

numbers = [1,2,3,4,5]
i = 0
while i < numbers.size
	n = numbers[i]
	i += 1
	# while文の中でnextを使う
	next if n.even?
	puts n
end
#=> 1
#   3
#   5

ftuits = ['apple','melon','orange']
numbers = [1,2,3,4]
fruits.each do |fruit|
	numbers.each do |n|
		# 繰り返し処理が入れ子になっている場合は、一番内側のループだけが中断される
		next if n.even?
		puts "#{fruit}, #{n}"
	end
end
#=> apple, 1
# apple, 3
# melon, 1
# melon, 3
# orange, 1
# orange, 3
```

#### redo
繰り返し処理をやり直したい。そんなときはredoを使う。
```ruby
foods = ['ピーマン','トマト','セロリ']
foods.each do |food|
  print "#{food}は好きですか？ => "
  # sampleは配列からランダムに1要素を取得するメソッド
  answer = ['はい','いいえ'].sample
  puts answer 
  
  # はいと答えなければもう一度聞き直す
  redo unless answer == 'はい'
end

foods = ['ピーマン','トマト','セロリ']
count = 0
foods.each do |food|
  print "#{food}は好きですか？ => "
  # わざと「いいえ」しか答えないようにする
  answer = 'いいえ'
  puts answer
  
  count += 1
  # やりなおしは２回までにする
  redo if answer != 'はい' && count < 2
  
  # カウントをリセット
  count = 0
end
```

## 5章ハッシュやシンボルを理解する。

### ハッシュ
ハッシュはキーと値の組合wせでデータを管理するオブジェクトのこと。ほかの言語では連想配列やディクショナリ（辞書）、マップと呼ばれる。
ハッシュの作成は以下のような構文（ハッシュリテラル）を使う。
```ruby
# 空のハッシュを作る
{}

# キーと値の組み合わせを3つ格納するハッシュ
{ キー１ => 値１, キー２ => 値２, キー３ => 値３}

# 国ごとの通貨の単位を格納したハッシュ例（改行して書けるし、最後にカンマがついても問題なし)
# ちなみに同じキーの名称が存在していた場合は最後のキーの値が有効になる。
{
	'japan' => 'yen',
	'us' => 'dollar',
	'india' => 'rupee',
}
```

#### 要素の追加、変更、取得
```ruby
currencies = {'japan' => 'yen', 'us' => 'dollar', 'india' => 'rupee'}
#イタリアの通貨を追加
currencies['italy'] = 'euro'  #=> {"japan"=>"yen", "us"=>"dollar", "india"=>"rupee", "italy"=>"euro"}

# 既存の値を上書き
currencies['japan'] = '円' #=> {"japan"=>"円", "us"=>"dollar", "india"=>"rupee", "italy"=>"euro"}

# 指定したキーに対応する値を高速に取り出せる。(ハッシュの内部構造上、高速に取り出せる）
currencies['india'} #=> 'rupee'
# 存在しないキーの場合はnilが返される
currencies['brazil'] #=> nil
```

#### ハッシュを使った繰り返し処理
```ruby
currencies = {'japan' => 'yen', 'us' => 'dollar', 'india' => 'rupee'}

currencies.each do |key, value|
	puts "#{key} : #{value}"
end	
#=>japan : yen
#  us : dollar
#  india : rupee

# ブロック引数を一つにするとキーと値が配列に格納される
currencies.each do |key_value|
	key = key_value[0]
	value = key_value[1]
	puts "#{key} : #{value}"
end
```

#### ハッシュの同値比較、要素数の取得、要素の削除
```ruby
a = { 'x' => 1, 'y' => 2, 'z' => 3}

# 全てのキーと値が同じであればtrue(並び順が異なっていてもキーと値が同じならOK）
b = {'z' => 3, 'x' => 1, 'y' => 2}
a == b

# sizeメソッド（エイリアスはlengthメソッド）で要素の数を取得
{}.size　#=> 0
{ 'x' => 1, 'y' => 2, 'z' => 3}.size #=> 3

# 要素を削除
currencies = {'japan' => 'yen', 'us' => 'dollar', 'india' => 'rupee'}
currencies.delete('japan') #=> "yen"
currencies #=> {"us"=>"dollar", "india"=>"rupee"}
# 削除しようとしたキーが見つからないときはnilが返る
currencies.delete('italy') #=> nil

# ブロックを渡すとキーが見つからない時の戻り値を作成できる
currencies.delete('italy') {|key| "Not found: #{key}"}
```

### シンボル
公式ドキュメントでは次のように説明されている。
> シンボルを表すクラス。シンボルは任意の文字列と一対一に対応するオブジェクトです。
> 文字列の代わりに用いることもできまうが、必ずしも文字列と同じ振る舞いをするわけではありません。
> 同じ内容のシンボルかならず同一のオブジェクトです。
以下はシンボルを作るコードの例
```ruby
:apple
:japan
:ruby_is_fun

# 以下はシンボルと似た文字列を作るコード例
'apple'
'japan'
'ruby_is_fun'
```

#### シンボルと文字列の違い
```ruby
:apple.class #=> Symbol
'apple'.class #=> String
```
**シンボルはRubyの内部で整数として管理されている。** 表面的にはおなじように見えるが、中身は整数。そのため、比較するときは高速に処理できる。
```ruby
# 文字列よりもシンボルのほうが高速に比較できる。
'apple' == 'apple'
:apple == :apple
```
シンボルは「同じシンボルであれば全く同じオブジェクトである」という特徴がある。「大量の同じ文字列」と「大量の同じシンボル」を作成した場合、シンボルのほうがメモリの使用効率がよくなる。
以下のコードでobjekut_idから確認できる。
```ruby
:apple.object_id #=> 1928348
:apple.object_id #=> 1928348
:apple.object_id #=> 1928348

'apple'.object_id #=> 42603280
'apple'.object_id #=> 41677400
'apple'.object_id #=> 42670720
```
シンボルはイミュータブルなオブジェクトなので、文字列のように破壊的な変更はできない。
```ruby
# 文字列は破棄的な変更が可能
string = 'apple'
string.upcase!
string #=> "APPLE"

# シンボルはイミュータブルなので、破壊的な変更は不可能
symbol = :apple
symbol.upcase! #=> NoMethodError (undefined method `upcase!' for :apple:Symbol)
```

#### シンボルの特徴と主な用途
シンボルの特徴は以下の4点
- 表面上は文字列っぽいので、プログラマにとって理解しやすい
- 内部的には整数なので、コンピュータは高速に値を比較できる
- 同じシンボルは同じオブジェクトのため、メモリの使用効率が良い。
- イミュータブルなので、勝手に値が変えられる心配がない

```ruby
# 文字列をハッシュのキーにする
currencies = {'japan' => 'yen', 'us' => 'dollar', 'india' => 'rupee'}
# 文字列を使って値を出す
currencies['japan'] #=> "yen"

# シンボルをハッシュのキーにする
currencies = {:japan => 'yen', :us => 'dollar', :india => 'rupee'}
# シンボルを使って値を出す(文字列より高速)
currencies[:japan] #=> "yen"
```
オブジェクトのもつメソッド名
```ruby
'apple'.methods
#=> [:to_r, :encode, :encode!, :include?, :%, :*, :+, :count, :partition, :to_c, :sum, :next, :casecmp, :casecmp?, :insert, :bytesize, :match, :match?, :succ!, :<=>, :next!, :upto, :index, :replace, :==, :===, :chr, :=~, :rindex, :[], :[]=, :byteslice, :getbyte, :setbyte, :clear, :scrub, :empty?, :eql?, :-@, :downcase, :scrub!, :dump, :undump, :upcase, :+@, :c
:apple.methods
#=> [:match, :match?, :to_sym, :<=>, :to_proc, :to_s, :==, :===, :=~, :[], :slice, :encoding, :empty?, :upcase, :downcase, :capitalize, :swapcase, :id2name, :inspect, :intern, :length, :size, :succ, :next, :casecmp, :casecmp?, :between?, :<=,
```

### 続・ハッシュについて
#### ハッシュのキーにシンボルを使う。
シンボルがキーになる場合、=>を使わずに”シンボル： 値”という記法でハッシュを作成できる。
```ruby
# => ではなく、”シンボル: 値”の記法でハッシュを作成する。
currencies = {japan: 'yen', us: 'dollar', india: 'rupee'}
# 値を取り出すときは=>のときと変わらない
currencies[:us] #=> "dollar"
```
キーも値もシンボルの場合は、以下の通り
`{japan: :yen, us: :dollar, india: :rupee}`
上のハッシュと↓のハッシュは同じ
`{:japan => :yen, :us => :dollar, :india => :rupee}`


#### メソッドのキーワード引数とハッシュ
メソッドに引数を渡すとき、わりづらいときがある。以下の架空メソッドを例にして説明。
```ruby
def buy_burger(menu, drink, potato)
	#ハンバーガーを購入
	if drink
		# ドリンクを購入
	end
	if potato
		# ポテトを購入
	end
end

# チーズバーガーをとドリンクとポテトを購入
buy_burger('cheese', true, true)
# フィシュバーガーをとドリンクを購入
buy_burger('ｆｉｓｈ', true, false)
```
メソッドの引数が何を表しているのかすぐに理解できないので、可読性を上げるため、いかのように書く。
def メソッド名(キーワード引数１： デフォルト値１、　キーワード引数２： デフォルト値２)
	#メソッドの実装
end
架空メソッドを次のように書く
```ruby
def buy_burger(menu, drink: true, potato: true)
	# 省略
end
```
メソッドを呼び出す場合は”シンボル: 値”で引数を指定
```ruby
buy_burger('cheese', drink: true, potato: true)
buy_burger('fish', drink: true, potato: false)

# デフォルト値が設定されていれば、使わなくてもいい
# drink はデフォルト値のtrueを使うので指定しない
buy_burger('fish', potato: false)
# drinkもpotatoもデフォルト値のtrueを使うので指定しない
buy_burger('cheese')

# キーワード引数と一致するハッシュであれば、メソッドの引数として渡すことができる
params = {drink: true, potato: false}
buy_burger('fish', params)
```

### 例題：長さの単位変換プログラムを作成する
- メートル（m）、フィート（ft）、インチ（in）の単位を相互に変換する
- 第１引数に変換元の長さ（数値)、第２引数に変換元の単位、第３引数に変換後の単位を指定する
- メソッドの戻り地は変換後の長さ（数値）とする。端数が出る場合は少数第３位で四捨五入する

|単位|略称|ｍ換算|
|:-|:-:|-:|
|メートル|m|1.00|
|フィート|ft|3.28|
|インチ|in|39.37|

- テストコードのファイルから作成
- メソッドがないため失敗するのを確認
- 実装ファイルを作成し、テストが通るだけの１行の実装（今回は３９．３７の数値を返すだけ）を作成
- テストが正常に終了することを確認
- 実装していく。
- テストコードの実装

メートルとその他の単位との比率をハッシュで定義し、ハッシュを使って単位を変換する
- **変換前の単位の長さ　÷　変換前の単位の比率　×　変換後の単位の比率**

```ruby:test/convert_length_test.rb
require 'minitest/autorun'
require './lib/convert_length'

class ConvertLengthTest < Minitest::Test
	def test_convert_length
		assert_equal 39.37, convert_length(1, from: :m, to: :in)
		assert_equal 0.38, convert_length(15, from: :in, to: :m)
		assert_equal 10670.73 convert_length(35000, from: :ft, to: :m)
```
```ruby:lib/convert_length.rb
UNITS = {m: 1.0, ft: 3.28, in: 39.37}
def convert_length(length, from: , to:)
	(length / UNITS[from] * UNITS[to]).round(2)
```

### ハッシュについてもっと詳しく
#### ハッシュで使用頻度の高いメソッド
- keys
- values
- has_key?/key?/include?/member?

**■keys**
keysメソッドはハッシュのキーを配列として返す
```ruby
currencies = {japan: 'yen', us: 'dollar', india: 'rupee'}
currencies.keys #=> [:japan, :us, :india]
```

**■values**
valuesメソッドはハッシュの値を配列として返す。
```ruby
currencies = {japan: 'yen', us: 'dollar', india: 'rupee'}
currencies.values #=> ["yen", "dollar", "rupee"]
```

**■has_key?/key?/include?/member?**
has_key?メソッドはハッシュの中に指定されたキーが存在するかどうか確認するメソッド。
key?,include?,member? はhas_key?のエイリアスメソッド
```ruby
currencies = {japan: 'yen', us: 'dollar', india: 'rupee'}
currencies.has_key?(:japan) #=> true
currencies.has_key?(:italy) #=> false
```

#### ＊＊でハッシュを展開させる
＊＊をハッシュの前につけると、ハッシュリテラル内で他のハッシュのキーと値を展開できる
```ruby
h = { us: 'dollar', india: 'rupee'}
# 変数hのキーと値を**で展開する
{ japan: 'yen', **h}  #=> {:japan=>"yen", :us=>"dollar", :india=>"rupee"}
# **をつけない場合は構文エラー
{ japan: 'yen', h}  #SyntaxError ((irb):21: syntax error, unexpected '}', expecting =>)

# mergemメソッドを使うことでも展開できる
{ japan: 'yen'}.merge(h)  #=> {:japan=>"yen", :us=>"dollar", :india=>"rupee"}
```

#### 任意のキーワードを受け付ける＊＊引数
```ruby
# 想定外のキーワードはothers引数で受け取る
def buy_burger(menu, drink: true, potato: true, **others)
	# othersはハッシュとして渡されれる
	puts others
	# 省略
end

buy_burger('fish', drink: true, potato: false, salad: true, chicken: false)
```

#### ハッシュから配列へ、配列からハッシュへ
ハッシュはto_aメソッドを使って配列に変換できる
```ruby
currencies = {japan: 'yen', us: 'dollar', india: 'rupee'}
currencies.to_a  #=> [[:japan, "yen"], [:us, "dollar"], [:india, "rupee"]]
```
反対に、配列に対してto_hメソッドを呼ぶと配列をハッシュに変換できる。ただし、配列はキーと値の組み合わせごとに１つの配列である必要がある。
```ruby
array = [[:japan, "yen"], [:us, "dollar"], [:india, "rupee"]]
array.to_h  #=> {:japan=>"yen", :us=>"dollar", :india=>"rupee"}
```
to_hメソッドはRuby2.1からの比較的新しいメソッド。昔はHash[]に渡して変換していた。
```ruby
# キーと値のペアの配列をHash[]にわたす
array = [[:japan, "yen"], [:us, "dollar"], [:india, "rupee"]]
Hash[array]   #=> {:japan=>"yen", :us=>"dollar", :india=>"rupee"}

# キーと値が交互に並ぶフラットな配列をsplat展開しても良い(キーと値の組み合わせごとに配列で囲わなくてもいい）
array = [:japan, "yen", :us, "dollar", :india, "rupee"]
Hash[*array]  #=> {:japan=>"yen", :us=>"dollar", :india=>"rupee"}
```

#### ハッシュの初期値を理解する
ハッシュに対して存在しないキーを指定するとnilが返る。
```ruby
h = {}
h[:foo] #=> nil
```
nil以外の値を返したいときは、Hash.newでハッシュを作成し、初期値を引数に指定する。
```ruby
# キーがなければ'hello'を返す
h = Hash.new('hello')
h[:foo] #=> 'hello'
```
newの引数として初期値を指定した場合、初期値として毎回同じオブジェクトが返る。なので、初期値に対して破壊的な変更を適用するとほかの変数の値も一緒に変わるので注意が必要。
```ruby
h = Hash.new('hello')
a = h[:foo] #=> 'hello'
b = h[:bar] #=> 'hello'

# 変数1と変数bは同一オブジェクト
a.equal?(b) #=> true

# 変数aに破壊的な変更を適用すると、変数bの値も一緒に変わる
a.upcase!
a #=> 'HELLO'
b #=> 'HELLO'

# ちなみにハッシュ自身は空のまま
h #=> {}
```
ミュータブルなオブジェクトを初期値として返す場合はHash.newとブロックを組み合わせて初期値を返すことで問題を避けられる。
```ruby
h = Hash.new { 'hello' }
a = h[:foo] #=> 'hello'
b = h[:bar] #=> 'hello'

# 変数1と変数bは同一オブジェクト
a.equal?(b) #=> false

# 変数aに破壊的な変更を適用すると、変数bの値も一緒に変わる
a.upcase!
a #=> 'HELLO'
b #=> 'hello'

# ちなみにハッシュ自身は空のまま
h #=> {}
```
Hash.newにブロックを与えると、ブロック引数としてハッシュ自身と見つからなかったキーが渡される。ブロック引数を使って、ハッシュにキーと初期値も同時に設定するコードもよく使われる。
```ruby
# 初期値を返すだけでなく、ハッシュに指定されたキーと初期値を同時に設定する
h = Hash.new { |hash, key| hash[key] = 'hello' }
h[:foo] #=> 'hello'
h[:bar] #=> 'hello'

# ハッシュにキーと値が追加されている
h  #=> {:foo=>"hello", :bar=>"hello"}
```

### シンボルについてもっと詳しく
#### シンボルを作成するさまざまな方法
以下のような$@が使える（$はグローバル変数の、@はインスタンス変数の識別子としてそれぞれ有効
```ruby
:apple
:APPLE
:ruby_is_fun
:okay?
:welcome!
:_secret
:$dollar
:@at_mark
```
以下の文字列は無効(数字ではじまったり、ハイフンやスペースが含まれる文字列
```ruby
:12345      #=> SyntaxError
:ruby-is-fun #=> NameError
:ruby is fun #=> SyntaxError
:()          #=> SyntaxError
```
ただし、シングルクオートで囲めば有効になる。
シングルクオートの代わりにダブルクオートを使うと、文字列とおなじように式展開が使える
```ruby
name = 'Alice'
:"#{name.upcase}"  #=> :ALICE
```

#### ％記法でシンボルやシンボルの配列を作成する
%記法を使ってシンボルを作成することができる.%sを使う
```ruby
# !を区切り文字に使う
%s!ruby is fun!  #=> :"ruby is fun"

# ()を区切り文字に使う
%s(ruby is fun)  #=> :"ruby is fun"
```
シンボルの配列を作る場合は、%iを使う。この場合は空白文字が要素の区切りになる。
```ruby
%i(apple orange melon)  #=> [:apple, :orange, :melon]
```
改行文字を含めたり、式展開する場合は%Iを使う
```ruby
name = 'Alice'
# %iでは改行文字や式展開の構文が、そのままシンボルになる
%i(hello\ngood-bye #{name.upcase})  #=> [:"hello\\ngood-bye", :"\#{name.upcase}"]
# %Iでは改行m時や式展開が有効になったうえでシンボルが作られる
%I(hello\ngood-bye #{name.upcase})  #=> [:"hello\ngood-bye", :ALICE]
```

#### シンボルと文字列の関係
文字列とシンボルは似ていても別物なので互換性がないので、連結するとエラーになる。
```ruby
string = 'apple'
symbol = :apple

string == symbol  #=> false
string + symbol   #=>TypeError (no implicit conversion of Symbol into String)
```
ただし、to_symメソッド（エイリアスメソッドはintern)を使うと文字列をシンボルに変換できる。
```ruby
string = 'apple'
symbol = :apple

string.to_sym           #=> :apple
string.to_sym == symbol #=> true
```
反対に、シンボルを文字列に変換する場合はto_sメソッド（エイリアスメソッドはid2name)を使う。
```ruby
string = 'apple'
symbol = :apple

symbol.to_s
string == symbol.to_s  #=> true
string + symbol.to_s   #=>"appleapple"
```

### ５章のまとめ
#### column メソッド定義時の引数の順番
メソッドを定義する場合、その種類ごとに並ぶ順番が決まっている
- 通常の引数
- デフォルト値付きの引数
- 可変長引数（１つだけ）
- 通常の引数
- キーワード引数
- `**`を使った任意のキーワード引数（１つだけ）
- &を使ったブロックを受け取る引数（１つだけ）

例として、以下のようなメソッド定義は文法的にエラーとならない。
```ruby
def foo(a, b, c = 3, d = 4, *ef, g, h, i: 9, j: 10, **kl, &block)
	"a: #{a}, b:#{b}, c: #{c}, d: #{d}, ef: #{ef}, g: #{g}, h: #{h},　i: #{i},j: #{j}, kl: #{kl}, block: #{block}"
end

foo(1,2,3,4,5,6,7,8,i: 9, j: 10, k: 11, l: 12) { 13 }
#=> "a: 1, b:2, c: 3, d: 4, ef: [5, 6], g: 7, h: 8,　i: 9,j: 10, kl: {:k=>11, :l=>12}, block: #<Proc:0x0000000004ed1a30@(irb):80>"
```

#### column よく使われるイディオム(1) 条件分岐で変数に代入 / &.演算子
条件分岐や真偽値の扱いでよく使われる定番の書き方(イディオム)を紹介
```ruby
# 国名に応じて通貨を返す（該当する通貨がなければnil)
def find_currency(country)
	currencies = { japan: 'yen', us: 'dollar', india: 'rupee' }
	currencies[country]
end

# 指定された国の通貨を大文字にして返す
def show_currency(country)
	currency = find_currency(country)
	# nilでないことをチェック(nilだとupcaseが呼び出せないため)
	if currency
		currency.upcase
	end
end

# 通貨が見つかる場合と見つからない場合の結果を表示
show_currency(:japan) #=> "YEN"
show_currency(:italy) #=> nil
```
変数への代入自体が戻り値をもつため、下記のようにif文のなっかで直接変数に代入する。
```ruby
def show_currency(country)
	# 条件分岐ないで直接変数に代入してしまう。(値がしゅとくできれば真、できなければ偽)
	if currency = find_currency(country)
		currency.upcase
	end
end
```

ちなみに、Ruby2.3から登場した&.演算子を使うことで、nilかもしれないオブジェクトに対して安全にメソッドを使うことができるようになった。
```ruby
# nil以外のオブジェクトであれば、a.upcaseと書いた場合と同じ結果になる。
a = 'foo'
a&.upcase  #=> "FOO"

# nilであれば、nilを返す(a.upcaseと違ってエラーにはならない)
a = nil
a&.upcase #=> nil
```
なので、if文による条件分岐もリファクタリングできる
```ruby
def show_currency(country)
	currency = find_currency(country)
	# currencyがｎｉｌの場合を考慮して&.演算子でメソッドを呼び出す
	currency&.upcase
end
```
ちなみに、&.演算子は"safe navigation operator"という名前がつけられているが、&.の形が一人ぼっちで膝を抱えている姿に見えることから、"lonely operator(ぼっち演算子）"と呼ばれる個がもある。


#### column よく使われるイディオム（２）　||=を使った自己代入
`limit ||= 10`
このコードの意味は「変数limitがnilまたはfalseであれば、１０を代入する（それ以外はlimitの値をそのまま使う）」という意味
```ruby
limit = nil
limit ||= 10
limit #=> 10

limit = 20
limit ||= 10
limit #=> 20
```
n += 1がn = n + 1と展開できるのと同様、以下のように展開できる
`limit = limit || 10`


#### column よく使われるイディオム（３）　!!を使った真偽値の型変換
「確実にtrueまたはfalseを返すイディオム」
Rubyでは「nilまたはfalseであれば偽、それ以外は全て真」として扱われる。独自にtrue,falseを返すメソッドを作る場合の架空のコードを考えてみる
```ruby
def user_exists?
	# データベースなどからユーザを探す（なければnil)
	user = find_user
	if user	
		# userが見つかったのでtrue
		true
	else
		# userが見つからなかったのでfalse
		false
	end
end
```
上のコードは次のようにコンパクトに書ける
```ruby
def user_exists?
	!!find_user
end
```
!!とは、何なのか？  !は否定の演算子。!Aと書いた場合、Aが真であればfalseを、そうでなければtrueを返す。このときに値がtrueまたはfalseに変換される。それをもう一度反転することで真偽値が元に戻る
irbで以下のとおり確認できる
```ruby
!!true   #=> true
!!1      #=> true
!!false  #=> false
!!nil    #=> false
```

## 6章　正規表現を理解する
#### 正規表現の便利さを知る
以下の英文の中からプログラミング言語っぽい単語を抜き出してみる
```
I love Ruby.
Python is a great language.
Java and JavaScript are different.
```
"Ruby","Python","Java","JavaScript"を抜き出すのがプログラムの要件
```ruby
text = <<TEXT
I love Ruby.
Python is a great language.
Java and JavaScript are different.
TEXT

text.scan(/[A-Z][A-Za-z]+/)  #=> ["Ruby", "Python", "Java", "JavaScript"]
```
頭が大文字から始まる単語を抽出している。

郵便番号がハイフンで区切られていない場合の文章を修正する。
```ruby
text = <<TEXT
私の郵便番号は1234567です。
僕の住所は6770056　兵庫県西脇市板波町1234だよ。
TEXT
# irb --noreadline で実行すると文字コードのエラーになる。
text = "私の郵便番号は1234567です。\n僕の住所は6770056　兵庫県西脇市板波町1234だよ。"

puts text.gsub(/(\d{3})(\d{4})/,'\1-\2')
```

### Rubyにおける正規表現オブジェクト
正規表現オブジェクトはスレッシュでパターンを囲んで作成する。（正規表現リテラル）
`/正規表現/`

正規表現と文字列を比較する場合は=~がよく使われる。文字列のマッチした位置が返される
```ruby
# マッチした場合はマッチした文字列の開始位置が返る（つまり真）
'123-4567' =~ /\d{3}-\d{4}/  #=> 0

# マッチしない場合はnilが返る(つまり偽）
'hello' =~ /\d{3}-\d{4}/  #=> nil
```
!~を使うとマッチしなかったときにtrue,マッチしたときにfalseを返す
```ruby
# マッチしなければtrue
'hello' !~ /\d{3}-\d{4}/   #=> true

# マッチすればfalse
'123-4567' !~ /\d{3}-\d{4}/ #=> false
```

#### 正規表現のキャプチャを利用する
正規表現にはキャプチャと呼ばれる便利な機能がある。キャプチャは()を使って抜き出したい部分を指定する。
```ruby
text = '私の誕生日は1977年7月17日です。'
m = /(\d+)年(\d+)月(\d+)日/.match(text)
m[1] #=> 1977
m[2] #=> 7
m[3] #=> 17
```
matchメソッドではマッチしなかった場合はnilが返される。なので、条件分岐の中で変数への代入も同時にできる。
```ruby
text = '私の誕生日は1977年7月17日です。'
# 真偽値の判定とローカル変数への代入を同時にやる
if m = /(\d+)年(\d+)月(\d+)日/.match(text)
	# マッチした場合の処理(ローカル変数のmを使う)
else
	# アンマッチの場合の処理
end
```
MatchDateは[]を使って正規表現の処理結果を配列と同じ方法で取得できる
```ruby
text = '私の誕生日は1977年7月17日です。'
m = /(\d+)年(\d+)月(\d+)日/.match(text)
# マッチした部分全体を取得する
m[0]  #=> "1977年7月17日"

# キャプチャの1番目を取得
m[1]  #=> "1977"

# キャプチャの2番めから2個取得する
m[2, 2]  #=> ["7", "17"]

# 最後のキャプチャを取得する
[m-1]  #=> "17"

# Rangeを使って取得する
m[1..3] #=> ["1977", "7", "17"]
```
なお、matchメソッドはStringクラスとRegexpクラスの両方に定義されているので、文字列と正規表現を入れ替えても動作する。
```ruby
text = '私の誕生日は1977年7月17日です。'
m = text.match(/(\d+)年(\d+)月(\d+)日/)
```

#### キャプチャの結果に名前をつける
「何番目が何の値か」ということをプログラマが意識して覚えないといけないのは面倒。そんなとき、キャプチャの(?<name>)というメタ文字を使うことで名前をつけることができる
```ruby
text = '私の誕生日は1977年7月17日です。'
m = /(?<year>\d+)年(?<month>\d+)月(?<day>\d+)日/.match(text)  #=> #<MatchData "1977年7月17日" year:"1977" month:"7" day:"17">
# シンボルで名前を指定してキャプチャを取得
m[:year]  #=> 1977
m[:month] #=> 7
m[:day]   #=> 17

# 文字列で指定しても抽出できる。
m['year']  #=> 1977

# 連番で指定しても抽出できる
m[2]  #=> 7
```

左辺に正規表現リテラルを、右辺に文字列を置いて=~演算子を使うと、キャプチャの名前がそのままローカル変数に割り当てられる
```ruby
text = '私の誕生日は1977年7月17日です。'
# キャプチャの名前がそのままローカル変数に割り当てられる
if /(?<year>\d+)年(?<month>\d+)月(?<day>\d+)日/ =~ text
	puts "#{year}/#{month}/#{day}"
end
#=> 1977/7/17
```
ただし、左辺と右辺を逆にすると使えない
```ruby
text = '私の誕生日は1977年7月17日です。'
# 正規表現が右辺にくるとローカル変数が作成されない
if text =~ /(?<year>\d+)年(?<month>\d+)月(?<day>\d+)日/
	puts "#{year}/#{month}/#{day}"
end
#=> NameError (undefined local variable or method `year' for main:Object)
```
変数に入れたりした場合も同様なので、正規表現リテラルを直接左辺におかないと使えない
```ruby
text = '私の誕生日は1977年7月17日です。'
regexp = /(?<year>\d+)年(?<month>\d+)月(?<day>\d+)日/
# 正規表現オブジェクトが変数に入ったりした場合も無効
if regexp =~ text
	puts "#{year}/#{month}/#{day}"
end
#=> NameError (undefined local variable or method `year' for main:Object)
```

#### 正規表現と組み合わせると便利なStringクラスのメソッド
- scan
- [],slice, slice!
- split
- gsub, gsub!

**■scan**
scanメソッドは引数で渡した正規表現にマッチする部分を配列に入れて返す
`'123 456 789'.scan(/\d+/)  #=> ["123", "456", "789"]`
正規表現に（）があると、キャプチャされた部分が配列の配列になって返ってくる
```ruby
'1997年7月17日　2016年12月31日'.scan(/(\d+)年(\d+)月(\d+)日/)
#=> [["1997", "7", "17"], ["2016", "12", "31"]]
```
グループ化はしたいが、キャプチャしたくない（マッチした文字列全体を取得したい）という場合は、(?:)というメタ文字を使う。
```ruby
'1997年7月17日　2016年12月31日'.scan(/(?:\d+)年(?:\d+)月(?:\d+)日/)
#=> ["1997年7月17日", "2016年12月31日"]

# (?:)を使わなくても、そもそも()で囲わなければいい。
'1997年7月17日　2016年12月31日'.scan(/\d+年\d+月\d+日/)
#=> ["1997年7月17日", "2016年12月31日"]
```

**■[], slice, slice!**
[]に正規表現を渡すと、文字列から正規表現にマッチした部分を抜き出す
```ruby
text = '郵便番号は123-4567です.'
text[/\d{3}-\d{4}/]  #=> "123-4567"
```
マッチする部分が複数ある場合、最初にマッチした文字列が返される
```ruby
text = '123-4567 456-7890'
text[/\d+{3}-\d{4}/]  # => "123-4567"
```
キャプチャを使うと第2引数で何番目のキャプチャを取得するか指定できる
```ruby
text = '誕生日は1977年7月17日です。'

# 第2引数がないとマッチした部分全体が返る
text[/(\d+)年(\d+)月(\d+)日/]   #=> "1977年7月17日"

# 第2引数を指定して3番目のキャプチャを取得する
text[/(\d+)年(\d+)月(\d+)日/, 3] #=> "17"
```
sliceは[]のエイリアスメソッド
```ruby
text = '郵便番号は123-4567です'
text.slice(/\d{3}-\d{4}/)  #=> "123-4567"

text = '誕生日は1977年7月17日です'
text.slice(/(\d+)年(\d+)月(\d+)日/, 3) #=> "17"
```
slice!にするとマッチした部分が文字列から破壊的に取り除かれる。
```ruby
text = '郵便番号は123-4567です'
text.slice!(/\d{3}-\d{4}/)
text #=> "郵便番号はです"
```

**■split**
splitに正規表現を渡すと、マッチした文字列を区切り文字にして文字列を分解し、配列として返す。
```ruby
text = '123, 456-789'

# 文字列で区切り文字を指定する
text.split(',')  #=> ["123", " 456-789"]

# 正規表現を使ってカンマまたはハイフンをき切り文字に指定する
text.split(/,|-/)  #=> ["123", " 456", "789"]
```

**■gsub, gsub!**
gsubメソッドをｔ浮かうと、第1引数の正規表現にマッチした文字列を第2引数の文字列で置き換える。
```ruby
text = '123, 456-789'

# 第1引数に文字列を渡すと、完全一致する文字列を第2引数で置き換える
text.gsub(',', ':')  #=> "123: 456-789"

# 正規表現を渡すと、マッチした部分を第2引数で置き換える
text.gsub(/,|-/, ':')  #=> "123: 456:789"
```

キャプチャを使うと、第2引数で\1や\2のようにキャプチャの文字列を連番で参照できる
```ruby
text = '誕生日は1977年7月17日です'
text.gsub(/(\d+)年(\d+)月(\d+)日/, '\1-\2-\3')  #=> "誕生日は1977-7-17です"
```
名前つきキャプチャの場合は\k<name>のようにして参照する
```ruby
text = '誕生日は1977年7月17日です。'
text.gsub(
  /(?<year>\d+)年(?<month>\d+)月(?<day>\d+)日/,
  '\k<year>-\k<month>-\k<day>'
)
#=> "誕生日は1977-7-17です"
```
第2引数にハッシュを渡して、変換ルールを指定することができる
```ruby
text = '123,456-789'
#カンマはコロンに、ハイフンはスラッシュに置き換える
hash = { ',' => ':', '-' => '/' }
text.gsub(/,|-/, hash)  #=> "123:456/789"
```
第2引数を渡す代わりに、ブロックの戻り値で置き換える文字列を指定することも可能
```ruby
text = '123,456-789'
# カンマはコロンに、それ以外はスラッシュに置き換える
text.gsub(/,|-/) { |matched| matched == ',' ? ':' : '/' }  
#=> "123:456/789"
```
gsub!メソッドは文字列の内容を破壊的に置換する
```ruby
text = '123,456-789'
text.gsub!(/,|-/, ':')
text #=> "123:456:789"
```


### Rubyのハッシュ記法を変換する
シンボルがキーであるものについては=>ではなく新しい記法に修正するプログラムを作成する
```ruby
    old_syntax = <<-TEXT
      {
        :name => 'Alice',
        :age=>20,
        :gender   =>  :female
      }
    TEXT
# 新しい記法で以下のような出力に変更したい
    expected = <<-TEXT
      {
        name: 'Alice',
        age: 20,
        gender: :female
      }
    TEXT
```
#### ハッシュ記法変換プログラムを実装する
上記の記法を変換するために、
「文字列を1行ずつ分割して、各行の":"の位置と"=>"の位置を取得して、その間にある文字列を取り出して……」という面倒くさい処理じゃなくても正規表現なら簡単に実装できる
- まずは:をマッチ
- シンボルのあとにアルファベットや数字、アンダースコアが続くので、
  [a-z0-9_]+
  \w+
  でマッチさせる
- 古い記法の「=>」が後に続くので、「=>」でマッチさせる
- 「=>」の前後のスペースがまちまちなので、単語のスペースが0個以上`:\w+ *`でスペースの後に`*`を入れる
  `:\w+ *=> *' 「=>」の後ろのスペースも対象とする。
- 単語を取得するには（）でキャプチャする
  `:(\w+) *=> *`
上記の流れで正規表現を確認したら、下記の通りgsubメソッドを使って変換する
```ruby:convert_hash_syntax.rb
def convert_hash_syntax(old_syntax)
	old_syntax.gsub(/:(\w+) *=> */, '\1: ')
end
```

### 正規表現オブジェクトについてもっと詳しく
#### 正規表現オブジェクトを作成するさまざまな方法  
正規表現オブジェクトは/ / を使う方法以外もある。１つはRegexp.new(エイリアスメソッドはRegexp.compile)の引数にパターンを渡す方法
```ruby
# /\d{3}-\d{4}/と書いた場合と同じ
Regexp.new('\d{3}\d{4}')
```
もうひとつは%r　を使う方法
```ruby
# スラッシュで囲むと、スラッシュをエスケープする必要がある。
/\http:\/\/example\.com/

# %rを使うとスラッシュをエスケープしなくていい
%r!http://example\.com!

# !ではなく｛｝を区切り文字にもできる
%r{http://example\.com}
```
/ / や %r の中で#{}を使うと変数の中身を展開することができる
```ruby
pattern = '\d{3}-\d{4}'
# 変数が展開されるので/\d{3}-\d{4}/と書いたことと同じになる
'123-4567' =~ /#{pattern}/  #=> 0
```

#### case文で正規表現を使う
case文のwhen節で正規表現を使える
```ruby
text = '03-1234-5678'

case text
when /^\d{3}-\d{4}$/
	puts '郵便番号です'
when /^\d{4}\/\d{1,2}\/\d{1,2}$/
	puts '日付です'
when /^\d+-\d+-\d+$/
	puts '電話番号です'
end
#=> 電話番号です
```


#### 正規表現オブジェクト作成時のオプション
1つはiオプション。アルファベットの大文字と小文字の違いを無視する
```ruby
# iオプションをつけると大文字小文字を区別しない
'HELLO' =~ /hello/i  #=> 0

# %rを使った場合も最後にオプションをつけられる
'HELLO' =~ %r{hello}i  #=> 0

# Regexp.newを使う場合は、定数を渡す。
regexp = Regexp.new('hello', Regexp::IGNORECASE)
'HELLO' =~ regexp #=> 0
```
mオプションは任意の文字を表すドット(.)が改行文字にもマッチする
```ruby
# mオプションがないと.は改行文字にマッチしない
"Hello\nBye" =~ /Hello.Bye/  #=> nil

# mオプションをつけると.が改行文字にもマッチする
"Hello\nBye" =~ /Hello.Bye/m  #=> 0

# Regexp.newを使う場合は、以下の定数を渡す
regexp = Regexp.new('Hello.Bye', Regexp::MULTILINE)
"Hello\nBye" =~ regexp  #=> 0
```
xオプションを使うと、空白文字（半角スペースや改行文字）が無視され、＃を使って正規表現中にコメントが書ける
```ruby
regexp = /
  \d{3} # 郵便番号の先頭3桁
  -     # 区切り文字のハイフン
  \d{4} # 郵便番号の末尾4桁
/x
'123-4567' =~ regexp  #=> 0

# 空白を使いたい場合は、バックスラッシュでエスケープする
regexp = /
  \d{3} # 郵便番号の先頭3桁
  \ # 半角スペースで区切る
  \d{4} # 郵便番号の末尾4桁
/x
'123 4567' =~ regexp

# Regexp.newを使う場合は、以下の定数を渡す
# バックスラッシュを特別扱いしないように'TEXT'ヒアドキュメントを使う(シングルクオートで識別子を囲むと式展開が無効になる）
pattern = <<'TEXT'
  \d{3} # 郵便番号の先頭3桁
  -     # 区切り文字のハイフン
  \d{4} # 郵便番号の末尾4桁
TEXT
regexp = Regexp.new(pattern, Regexp::EXTENDED)
'123-4567' =~ regexp  #=> 0
```
オプションは同時に使える。Regexp.newの場合は論理和で連結する
```ruby
# i & m オプションを同時に使う
"HELLO\nBYE" =~ /Hello.Bye/im
regexp = Regexp.new('Hello.Bye', Regexp::IGNORECASE | Regexp::MULTILINE)
```


#### 組み込み変数でマッチの結果を取得する
Rubyには$で始まる特殊な変数（組み込み変数）が存在する。=~演算子やmatchメソッドを使う。
いくつかの組み込み変数にマッチした結果が代入される。
```ruby
text = '私の誕生日は1977年7月17日です。'

# =~やmatchメソッドを使うとマッチした結果が組み込み変数に代入される
text =~ /(\d+)年(\d+)月(\d+)日/

# MatchDataオブジェクトを取得する
$~  #=> #<MatchData "1977年7月17日" 1:"1977" 2:"7" 3:"17">

# マッチした部分全体を取得する
$&  #=> "1977年7月17日"

# 1番目～3番目のキャプチャを取得する
$1 #=> "1977"
$2 #=> "7"
$3 #=> "17"

# 最後のキャプチャ文字列を取得する
$+ #=> "17"

```
Atomなどでグループ化されたキャプチャは$1や$2で変数に格納される。Rubyのgsubの第2引数で使う場合は\1や\2で変数に格納されていた。
Rubyでも$1の組み込み変数に格納される。
組み込み変数を使うとどの記号がどの意味になるのかを理解しなければいけない。なので、matchメソッドを使って明示的にMatchDataオブジェクトを受け取るほうが可読性や保守性の面で優れいてると思う。

#### Regexp.last_matchでマッチの結果を取得する
Regexp.last_matchメソッドを使うと、先程説明した組み込み変数のように、=~演算子などで最後にマッチした結果を取得できる。
```ruby
text = '私の誕生日は1977年7月17日です。'

# =~演算子などを使うと、マッチした結果をRegexp.last_matchで取得できる
text =~ /(\d+)年(\d+)月(\d+)日/

# MatchDataオブジェクトを取得する
Regexp.last_match  #=> #<MatchData "1977年7月17日" 1:"1977" 2:"7" 3:"17">

# マッチした部分全体を取得する
Regexp.last_match(0)  #=> "1977年7月17日"

# 1番目～3番目のキャプチャを取得する
Regexp.last_match(1) #=> "1977"
Regexp.last_match(2) #=> "7"
Regexp.last_match(3) #=> "17"

# 最後のキャプチャを取得する
Regexp.last_match(-1) #=> "17"
```

#### 組み込み変数を書き換えないmatch?メソッド
Ruby2.4からmatch?メソッドが追加された。正規表現にマッチすればtrue、マッチしなければfalseを返す。
ただし、マッチしても組む込変数やRegexp.last_matchの内容を書き換えない。そのため、=~演算子やmatchメソッドよりも高速に動作する.
```ruby
# マッチすればtrueを返す
/\d{3}-\d{4}/.match?('123-4567')  #=> true

# マッチしても組み込み変数やRegexp.last_matchを書き換えない
# 前回の設定された値となる。
$~  #=> #<MatchData "1977年7月17日" 1:"1977" 2:"7" 3:"17">
Regexp.last_match  #=> #<MatchData "1977年7月17日" 1:"1977" 2:"7" 3:"17">

# ?をつけないmatchメソッドだと書き換わる
/\d{3}-\d{4}/.match('123-4567')
$~  #=> #<MatchData "123-4567">

# 文字列と正規表現を入れ替えてもOK
'123-4567'.match?(/\d{3}-\d{4}/)  #=> true
```

## 第7章　クラスの作成を理解する
### イントロダクション
#### この章の例題：改札機プログラム

**■改札機の機能**
表のように3つの駅と運賃が決められている

| | | |
|:-:|:-:|:-:|
|梅田| | |
|150|十三| |
|190|150|三国|

**■改札機プログラムの実行例**
以下のような仕様で実装する。
```ruby
# 改札機オブジェクトの作成
umeda = Gate.new(:umeda)
mikuni = Gate.new(:mikuni)

# 150円のきっぷを購入して梅田で乗車し、三国で降車する(NG)
ticket = Ticket.new(150)
umeda.enter(ticket)
kimuni.exit(ticket)  #=> false

# 190円のきっぷを購入して梅田で乗車し、三国で降車する（OK) 
ticket = Ticket.new(190)
umeda.enter(ticket)
mikuni.exit(ticket)  #=> true
```

### オブジェクト指向プログラミングの基礎知識
#### クラスを使う場合と使わない場合の比較
ユーザを表すデータをプログラム上で処理したいとする。ユーザはデータとして指名（first_nameとlast_name）と年齢を持つ。ハッシュと配列を使うなら以下のように実装できる。
```ruby
# ユーザのデータを作成する
users = []
users << {first_name: 'Alice', last_name: 'Ruby', age: 20 }
users << {first_name: 'Bob', last_name: 'Python', age: 30 }

# ユーザのデータを表示する
users.each do |user|
	puts "氏名： #{user[:first_name]} #{user[:last_name]}、年齢： #{user[:age]}"
end
#=>氏名： Alice Ruby、年齢： 20
#  氏名： Bob Python、年齢： 30
#=> [{:first_name=>"Alice", :last_name=>"Ruby", :age=>20}, {:first_name=>"Bob", :last_name=>"Python", :age=>30}]
```
氏名についてはメソッドを作っておくと、他にも氏名を使う場面が出てきたときに再利用できる
```ruby
# ユーザのデータを作成する
users = []
users << { first_name: 'Alice', last_name: 'Ruby', age: 20 }
users << { first_name: 'Bob', last_name: 'Python', age: 30 }

# 氏名を作成するメソッド
def full_name(user)
	"#{user[:first_name]} #{user[:last_name]}"
end

# ユーザのデータを表示する
users.each do |user|
	puts "氏名： #{full_name(user)}、年齢：#{user[:age]}"
end
#=>氏名： Alice Ruby、年齢： 20
#  氏名： Bob Python、年齢： 30
#=> [{:first_name=>"Alice", :last_name=>"Ruby", :age=>20}, {:first_name=>"Bob", :last_name=>"Python", :age=>30}]
```
ハッシュを使うとキーをタイプミスした場合にnilが返ってくる。間違ったキーを指定してもエラーにならないので、ミスに気づきにくい。
ほかにもハッシュは新しくキーを追加したり、内容を変更したりできるので「脆くて壊れやすいプログラムになりがち」
大きなプログラムになっってくると、とてもハッシュでは管理しきれなくなるので、Userクラスという新しいデータ型をつくり、そこにデータをいれたほうが堅牢なプログラムになる。
```ruby
# Userクラスを定義する
class User
	attr_reader :first_name, :last_name, :age

	def initialize(first_name, last_name, age)
		@first_name = first_name
		@last_name = last_name
		@age = age
	end
end

# ユーザのデータを作成する
users = []
users << User.new('Alice', 'Ruby', 20)
users << User.new('Bob', 'Python', 30)

# 氏名を作成するメソッド
def full_name(user)
	"#{user.first_name} #{user.last_name}"
end

# ユーザのデータを表示する
users.each do |user|
	puts "氏名： #{full_name(user)}、年齢： #{user.age}"
end
#=> 氏名： Alice Ruby、年齢： 20
#   氏名： Bob Python、年齢： 30
#=> [#<User:0x000000000521ea58 @first_name="Alice", @last_name="Ruby", @age=20>, #<User:0x0000000005225790 @first_name="Bob", @last_name="Python", @age=30>]
```
Userクラスを導入すると、タイプミスをしたときにエラーが発生する.
新しく属性（データ項目を追加したり、内容を変更したりすることも防止できる
また、クラスの内部にメソッドを追加することもでき、full_nameメソッドｗもUserクラス内部で定義したほうがシンプルになる
```ruby
# Userクラスを定義する
class User
	attr_reader :first_name, :last_name, :age
	
	def initialize(first_name, last_name, age)
		@first_name = first_name
		@last_name = last_name
		@age = age
	end
	
	# 引数にユーザを入れる必要がなくなる
	def full_name
		"#{first_name} #{last_name}"
	end 
end

# ユーザのデータを作成する
users = []
users << User.new('Alice', 'Ruby', 20)
users << User.new('Bob', 'Python', 30)

# ユーザのデータを表示する
users.each do |user|
	puts "氏名： #{user.full_name}、年齢： #{user.age}"
end
#=> 氏名： Alice Ruby、年齢： 20
#   氏名： Bob Python、年齢： 30
#=> [#<User:0x0000000005013b00 @first_name="Alice", @last_name="Ruby", @age=20>, #<User:0x0000000005174df0 @first_name="Bob", @last_name="Python", @age=30>]
```

#### オブジェクト指向プログラミング関連の用語
以下の用語がよく登場する
- クラス
- オブジェクト
- インスタンス
- レシーバ
- メソッド
- メッセージ
- 状態(ステート)
- 属性(アトリビュート,プロパティ)

**■クラス**  
クラスは一種のデータ型。「オブジェクトの設計図」とか「オブジェクトの雛形」と呼ばれたりすることもある。
Rubyではオブジェクトは甘楽図何らかのクラスに属している。クラスが同じなら保持している属性（データ項目）や使えるメソッドは（原則として）同じになる。

**■オブジェクト、インスタンス、レシーバ**  
クラスはあくまで設計図。車の設計図から赤い車や黒い車が作られるのと同様、オブジェクト指向プログラミングではクラスからさまざまなオブジェクトが作成できる。
同じクラスから作られても属性の中に保持されるデータ（名前や数値、色など）はオブジェクトにより異なる。
```ruby
# 「Alice Rubyさん、20歳」というユーザのオブジェクトを作成する
alice = USer.new('Alice', 'Ruby', 20)
# 「Bob Pythonさん、30歳」というユーザのオブジェクトを作成する
bob = User.new('Bob', 'Python', 30)

# どちらもfull_name メソッドを持つが、保持しているデータが異なるので戻り値は異なる
alice.full_name  #-> "Alice Ruby"
bob.full_name    #-> "Bob Python"
```
このようにクラスを元にして作られたデータの塊をオブジェクトと呼ぶ.場合によってはインスタンスと呼ぶこともある。
メソッドとの関係を説明する場合、オブジェクトのことをレシーバと呼ぶこともある。例えば、以下のサンプルコードがあったとする。
```ruby
user = User.new('Alice', 'Ruby', 20)
user.first_name
```
このサンプルコードは以下のようにセウt名される場合がある。
「2行目でUserオブジェクトのfirst_nameメソッドを呼び出している。」
「ここでのfirst_nameメソッドのレシーバはuserです」
レシーバは”recciver”で「受け取る人」や「受信者」を意味する。なので、「レシーバ」は「メソッドをよびだされた側」というニュアンスを出したいときに使われる。

**■メソッド、メッセージ**  
オブジェクトがもつ「動作」や「振る舞い」をメソッドと呼ぶ。「関数」や「サブルーチン」をイメージしてもらえればほぼOK.ただし、Rubyでは「関数」や「サブルーチン」と呼ぶことは無い。
```ruby
user = User.new('Alice', 'Ruby', 20)
user.first_name
```
このコードは「レシーバ」と「メッセージ」という用語を使って説明される場合もある。
「2行目ではuserというレシーバに対して、first_nameというメッセージを送っている」

**■状態（ステート）**  
オブジェクトごとに保持されるデータのことを「オブジェクトの状態（もしくはステート）」と呼ぶことがある。
例えば、「信号機オブジェクトの現在の状態は赤です」といった感じ。また、Userクラスが持つ「名前」や「年齢」といったデータも、オブジェクト指向の考えたで言うと「Userの状態」に含まれる

**■属性（アトリビュート、プロパティ）
オブジェクトの状態（オブジェクト内の書くデータ）は外部から取得したり変更したりできる場合がある。
たとえば以下のコードはuserの名前（first_name)を外部から取得したり、変更したりしている。
```ruby
class User
	# first_nameの読み書きを許可する
	attr_accessor :first_name
	# 省略
end
user = User.new('Alice', 'Ruby', 20)
user.first_name #=> "Alice"
# first_nameを変更する
user.first_name = 'ありす'
user.first_name #=> "ありす"
```
このようにオブジェクトから取得（もしくはオブジェクトに設定）できる値のことを属性（もしくはアトリビュートやプロパティ）と呼ぶ。多くの場合、属性の名前は名詞になっている。

### クラスの定義
#### オブジェクトの作成とinitializeメソッド
クラスからオブジェクトを作成する場合は以下のようにnewメソッドを使う。
`User.new`
このときに呼ばれるのがinitializeメソッド.
インスタンスを初期化するために実行したい処理があれば、このinitializeメソッドでその処理を実装する（特に必要がなければ定義しなくてもいい）
以下のコードでnewメソッドを呼び出したときに、initializeメソッドが呼ばれていることがわかる
```ruby
class User
	def initialize
		puts 'Initialized.'
	end
end
User.new
#=> Initialized.
```
initialaizeメソッドは特殊なメソッドで、外部から呼び出すことはできない。(デフォルトでpriveteメソッドになっている。)
```ruby
user = User.new
user.initialize
#=> NoMethodError (private method `initialize' called for #<User:0x0000000005136bb8>)
```
initializeメソッドに引数をつけると、newメソッドを呼ぶときにも引数が必要になる。

#### インスタンス変数とアクセサメソッド
インスタンス変数とは同じインスタンス（同じオブジェクト）の内部で共有される変数。インスタンス変数の変数名は必ず@で始める。
```ruby
class User
	def initialize(name)
		# インスタンス作成時に渡された名前をインスタンス変数に保存する
		@name = name
	end
	
	def hello
		# インスタンス変数に保存されている名前を表示する
		"Hello, I am #{@name}."
	end
end
user = User.new('Alice')
user.hello #=> "Hello, I am Alice."
```
メソッドやブロックの内部で作成される変数のことをローカル変数と呼ぶ。ローカル変数はメソッドやブロックが呼び出されるたびに毎回作り直される。
ローカル変数はアルファベットの少文字、またはアンダースコアで始める。
まだ作成されていないローカル変数を参照しようとエラーとなるが、インスタンス変数は作成（値を代入）する前にいきなり参照してもエラーにならない。
```ruby
# 未作成のローカル変数参照エラーの確認
class User
	def initialize(name)
		# インスタンス作成時に渡された名前をインスタンス変数に保存する
		@name = name
	end
	
	def hello
		# わざとローカル変数への代入をコメントアウトする
		# shuffled_name = @name.chars.shuffle.join
		"Hello, I am #{shuffled_name}."
	end
end
user = User.new('Alice')
user.hello 
#=> NameError (undefined local variable or method `shuffled_name' for #<User:0x0000000004ea8e78 @name="Alice">)
```
一方、インスタンス変数は作成前にいきなり参照してもエラーにならない
```ruby
class User
	def initialize(name)
		# わざとインスタンス変数への代入をコメントアウトする
		# @name = name
	end
	
	def hello
		"Hello, I am #{@name}."
	end
end
user = User.new('Alice')
# @nameを参照するとnilになる(つまり名前の部分に何も出ない)
user.hello  #=> "Hello, I am ."
```
インスタンス変数のタイプミスがあると、思いがけない不具合が発生する。インスタンス変数を参照したい場合は参照用のメソッドを作る
```ruby
class User
	def initialize(name)
		@name = name
	end
	
	# @nameを外部から参照するためのメソッド
	def name
		@name
	end
end
user = User.new('Alice')
# name メソッドを経由して@nameの内容を取得する
user.name  #=> "Alice"
```
インスタンス変数を外部から変更したい場合も変更用のメソッドを定義する。
Rubyは＝で終わるメソッドを定義すると、変数に代入うするような形式でメソッドを呼び出すことができる
```ruby
class User
	def initialize(name)
		@name = name
	end
	# @nameを外部から参照するためのメソッド
	def name
		@name
	end
	
	# @nameを外部から変更するためのメソッド
	def name=(value)
		@name = value
	end
end
user = User.new('Alice')
#　変数に代入しているようにみえるが、実際はname=メソッドを呼び出している
user.name = 'Bob'
user.name  #=> "Bob"
```
このようにインスタンス変数の値を読み書きするメソッドのことを「アクセサメソッド」と呼ぶ（他の言語では「ゲッターメソッド」や「セッターメソッド」と呼ぶ）。
単純にインスタンス変数の内容を外部から読み書きするのであれば、attr_accessorというメソッドを使って退屈なメソッド定義を省略することができる。
attr_accessorメソッドを使うと、以下のように書き換えられる
```ruby
class User
	# @nameを読み書きするメソッドが自動的に定義される
	attr_accessor :name
	
	def initialize(name)
		@name = name
	end
end
user = User.nae('Alice')
# @nameを変更する
user.name = 'Bob'
# @nameを参照するとnilになる
user.name #=> "Bob"
```
インスタンス変数の内容を読み取り専用にしたい場合はattr_accessorの代わりにattr_readerメソッドを使う
```ruby
class User
	# 読み取り専用のメソッドだけを自動的に定義する
	attr_reader :name
	
	def initialize(name)
		@name = name
	end
end
user = User.new('Alice')
# @nameの参照はできる
user.name #=> "Alice"

# @nameを変更しようとするとエラーになる
user.name = 'Bob'
#=> NoMethodError (undefined method `name=' for #<User:0x00000000052bd180 @name="Alice">)
```
書き込み専用にしたい場合はattr_writerを使う
```ruby
class User
	# 書き込み用のメソッドだけを自動的に定義する
	attr_writer :name
	
	def initialize(name)
		@name = name
	end
end
user = User.new('Alice')
# @nameは変更できる
user.name = 'Bob'

# @nameの参照はできない
user.name
"=> NoMethodError (undefined method `name' for #<User:0x0000000005116598 @name="Bob">)
```
カンマで複数の引数を渡すと、複数のインスタンス変数に対するアクセサメソッドを作成できる
```ruby
class User
	# @nameと@ageへのアクセサメソッドを定義する
	attr_accessor :name, :age
	
	def initialize(name, age)
		@name = name
		@age = age
	end
end
user = User.new('Alice', 20)
user.name #=> "Alice"
user.age  #=< 20
```

#### クラスメソッドの定義
インスタンスに含まれるデータ（つまりインスタンス変数）を読み書きする場合はインスタンスメソッドを定義する
```ruby
class User
	def initialize(name)
		@name = name
	end
	
	# これはインスタンスメソッド
	def hello
		# @nameの値はインスタンスによって異なる
		"Hello, I am #{@name}"
	end
end
alice = User.new('Alice')
# インスタンスメソッドはインスタンス（オブジェクト）に対して呼び出す。
alice.hello #=> "Hello, I am Alice."

bob = User.new('Bob')
# インスタンスによって内部のデータがことなるので、helloメソッドの結果も異なる
bob.hello  #=> "Hello, I am Bob."
```
ひとつひとつのインスタンスに含まれるデータは使わないメソッドを定義したい場合はメソッドの前にself.をつける。
```ruby
class User
	def initialize(name)
		@name = name
	end
	
	# self.を付けるとクラスメソッドになる。
	def self.create_users(names)
		names.map do |name|
			User.new(name)
		end
	end
	
	# これはインスタンスメソッド
	def hello
		"Hello, I am #{@name}."
	end
end
names = ['Alice', 'Bob', 'Carol']
# クラスメソッドの呼び出し
users = User.create_users(names)
users.each do |user|
	# インスタンスメソッドの呼び出し
	puts user.hello
end
#=> Hello, I am Alice
#   Hello, I am Bob
#    Hello, I am Carol
#=> [#<User:0x00000000050fe2e0 @name="Alice">, #<User:0x00000000050fe2b8 @name="Bob">, #<User:0x00000000050fe290 @name="Carol">]
```

#### column メソッド名の表記法について
Rubyではインスタンスメソッドを表す場合に”クラス名#メソッド名"と書くことがある。たとえば、String#to_iであれば、「Stringクラスのto_iというインスタンスメソッド」を表す
また、クラスメソッドの場合位は、”クラス名.メソッド名”（または”クラス名::メソッド名”）と書く。たとえば、File.exist?(またはFile::exist?)であれば、「Fileクラスのexist?というクラスメソッド」を表す

#### 定数
クラスの中に定数を定義することもできる。
```ruby
class Product
	# デフォルトの価格を定数として定義する
	DEFAULT_PRICE = 0
	
	attr_reader :name, :price
	
	def initialize(name, price = DEFAULT_PRICE)
		@name = name
		@price = price
	end
end

product = Product.new('A free movie')
product.price  #=> 0
```
定数は必ず大文字で始める必要がある。慣習的にアルファベットの大文字と数字、それにアンダースコアで構成されることが多い。


#### Column RDocでAPIドキュメントを作成する
`$ rdoc lib/gate.rb`


#### selfキーワード
javaやC#でいうthisキーワードとほぼ同じ。
メソッドの内部でほかのメソッドを呼び出す場合は暗黙的にselfに対してメソッドを呼び出している。
以下はselfなしでnameメソッドを呼び出す場合と、self付きで呼び出す場合、直接インスタンスを呼び出す３パターン
```ruby
class User
	attr_accessor :name
	
	def initialize(name)
		@name = name
	end
	
	def hello
		# selfなしでnameメソッドを呼ぶ
		"Hello, I am #{name}."
	end
	
	def hi
		# self付きでnameメソッドを呼ぶ
		"Hi, I am #{self.name}"
	end
	
	def my_name
		# 直接インスタンス変数の@nameにアクセスする
		"My name is #{@name}."
	end
end
user = User.new('Alice')
user.hello   #=> "Hello, I am Alice."
user.hi      #=> "Hi, I am Alice"
user.my_name #=> "My name is Alice."

```


#### selfのつけ忘れで不具合が発生するケース
値をセットするname=メソッドの場合は不具合が発生する。
```ruby
class User
	attr_accessor :name
	
	def initialize(name)
		@name = name
	end
	
	def rename_to_bob
		# selfなしでname=メソッドを呼ぶ（？）
		name = 'Bob'
	end

	def rename_to_carol
		# self付きでname=メソッドを呼ぶ
		self.name = 'Carol'
	end
	
	def rename_to_dave
		# 直接インスタンス変数を書き換える
		@name = 'Dave'
	end
end
user = User.new('Alice')

# Bobにリネーム・・・・・・できてない！！
user.rename_to_bob
user.name  #=> "Alice"

# Carolにリネーム
user.rename_to_carol
user.name  #=> "Carol"

# Daveにリネーム
user.rename_to_dave
user.name  #=> "Dave"
```
セッターメソッドを呼び出したい場合は、必ずselfを付ける必要がある。
```ruby
def rename_to_bob
	# メソッド内でセッターメソッドを呼び明日場合はselfを必ず付ける！！
	self.name = name
end
```

#### クラスメソッドやクラス構文直下のself
クラス定義内に登場するselfは場所によって「そのクラスのインスタンス自身」を表したり、「クラス自身」を表したりする。
```ruby
class Foo
	# 注：このputsはクラス定義の読み込み時に呼び出される
	puts "クラス構文の直下のself: #{self}"
	
	def self.bar
		puts "クラスメソッド内のself: #{self}"
	end
	
	def baz
		puts "インスタンスメソッド内のself: #{self}"
	end
end
#=> クラス構文の直下のself: Foo
#=> :baz

Foo.bar #=>クラスメソッド内のself: Foo
        #=> nil

foo = Foo.new
foo.baz  #=>インスタンスメソッド内のself: #<Foo:0x00000000050ebed8>
         #=> nil
```
次のコードはエラーになる。
```ruby
class Foo
	def self.bar
		#クラスメソッドからインスタンスメソッドを呼び出す（エラー）
		self.baz
	end
	
	def baz
		# インスタンスメソッドからクラスメソッドを呼び出す（エラー）
		self.bar
	end
end
#=> :baz

Foo.bar #=> NoMethodError (undefined method `baz' for Foo:Class)

foo = Foo.new
foo.baz #=> NoMethodError (undefined method `bar' for #<Foo:0x00000000051c2a78>)
```  
クラス構文の直下ではクラスメソッドを呼び出すことができる。なぜならselfがどちらも「クラス自身」になるから。ただし、この場合でもクラスメソッドを定義したあと、つまりクラスメソッドの定義よりも下側でクラスメソッドを呼び出す必要がある。
```ruby
class Foo
	# この時点ではクラスメソッドbarが定義されていないので呼び出せない
	# (NoMethodErrorが発生する)
	# self.bar
	
	def self.bar
		puts 'hello'
	end
	
	# クラス構文の直下でクラスメソッドを呼び出す
	# (クラスメソッドbarが定義された後なので呼び出せる)
	self.bar
end
#=> hello
```
Rubyの場合、クラス定義自体も上から順番に実行されるプロgラムになっている。クラス構文の直下でクラスメソッドを呼び出すことができる。

#### クラスメソッドをインスタンスメソッドで呼び出す
クラスメソッドをインスタンスメソッドで呼び出す場合
```ruby
class Product
	attr_reader :name, :price
	
	def initialize(name, price)
		@name = name
		@price = price
	end
	
	# 金額を整形するクラスメソッド
	def self.format_price(price)
		"#{price}円"
	end
	
	def to_s
		# インスタンスメソッドからクラスメソッドを呼び出す
		formatted_price = Product.format_price(price)
		# もしくはこう書く        self.format_price(price)
		"name: #{name}, price: #{formatted_price}"
	end
end

product = Product.new('A great movie', 1000)
product.to_s  #=> "name: A great movie. price: 1000 円"
```

### クラスの継承
クラス図は多くの場合、スーパークラスを上に、サブクラスを下に配置し、サブクラスからスーパークラスへ向かって矢印を伸ばすことで、サブクラスがスーパークラスを継承していることを表す。
継承はときどき「スーパークラスの機能を全部引き継ぐためのしくみ」とみなされる場合があるが、それは誤解です。そのように考えると非常に扱いづらいクラスができあがってしまう。継承を使いたいときは機能ではなく、性質や概念の共通点に着目する。
性質や概念が共通しているかどうか（つまりクラスの継承が適切かどうか）を判断する方法の１つは、
「サブクラスはスーパークラスの一種である（サブクラス is a スーパークラス）」
と声に出して読んだときに違和感がないか確かめる。これは「is-aの関係」と呼ばれる。例えば販売管理を行うシステムで、商品クラスがスーパークラス、DVDクラスがサブクラスだった場合、
「DVDは商品の一種である（DVD is a product)」
と声に出して読んでも違和感がない。こういうケースは適切な継承関係である可能性が高い。
また、サブクラスはスーパークラスの性質を特化したもの。
反対にスーパークラスはサブクラスの性質を汎化したもの。
という関係も成り立つ。
「特化」とは性質がより細かく具体的になること。
「汎化」とは性質がよるい大雑把に抽象化されること。

#### デフォルトで継承されるObjectクラス
```ruby
class User
end
# クラスにはメソッドを何一つ定義していないが、to_sメソッドやnil?メソッドを呼び出すことができる
user = User.new
user.to_s  #=> "#<User:0x0000000004dbfe30>"
user.nil?  #=> false
User.superclass #=> Object
user.methods.sort #
=> [:!, :!=, :!~, :<=>, :==, :===, :=~, :__id__, :__send__, :class, :clone, :define_singleton_method, :display, :dup, :enum_for, :eql?, :equal?, :extend, :freeze, :frozen?, :hash, :inspect, :instance_eval, :instance_exec, :instance_of?, :instance_variable_defined?, :instance_variable_get, :instance_variable_set, :instance_variables, :is_a?, :itself, :kind_of?, :method, :methods, :nil?, :object_id, :private_methods, :protected_methods, :public_method, :public_methods, :public_send, :remove_instance_variable, :respond_to?, :send, :singleton_class, :singleton_method, :singleton_methods, :taint, :tainted?, :tap, :then, :to_enum, :to_s, :trust, :untaint, :untrust, :untrusted?, :yield_self]
```

#### オブジェクトのクラスを確認する
```ruby
user = User.new
user.class #=> User

# userはUserクラスのインスタンスか？
user.instance_of?(User)  #=> true

# userはStringクラスのインスタンスか？
user.instance_of?(String)  #=>false
```
継承関係(is-a関係にあるかどうか）を含めて確認したい場合はis_a?メソッド（エイリアスメソッドはkind_of?）を使う。
```ruby

# insatnce_of?はクラスが全く同じでないとtrueにならない
user.instance_of?(Object)  #=> false

# is_a?はis-a関係にあればtrueになる
user.is_a?(User)
user.is_a?(Object)
user.is_a?(BasicObject)
# is-a関係にない場合はfalse
user.is_a?(String)
```

#### 他のクラスを継承したクラスを作る
Product（商品）クラスとそれを継承したDVDクラスを作成。

```ruby
class Product
end

# 継承するDVDクラスは以下のように定義する
class DVD < Product
end
```

#### superでスーパークラスのメソッドを呼び出す
ProdcutクラスとDVDクラスに属性を追加してみる。Productクラスは商品名（name）と価格（price）という属性を持つ
```ruby
class Prodcut
	attr_reader :name, :price
	
	def initialize(name, price)
		@name = name
		@price = price
	end
end
product = Product.new('A great movie', 1000)
product.name 
product.price 
```
DVDクラスはこれらに加えて再生時間（running_time）を持つことにします。initializeメソッドでも引数を３つ受け取るようにする。
```ruby
class DVD < Product
	# nameとpriceはスーパークラスでattr_readerが設定されているので定義不要
	attr_reader :running_time
	
	def initialize(name, price, running_time)
		# スーパークラスにも存在している属性
		# @name = name
		# @price = price
		# 上のように実装するより、スーパークラスのinitializeメソッドを読んだほうがいい
		super(name, price)
		# DVDクラス独自の属性
		@running_time = running_time
	end
end
dvd = DVD.new('A great movie', 1000, 120)
dvd.name
dvd.price
dvd.running_time
```

#### メソッドのオーバーライド
to_sメソッドはオブジェクトの内容を文字列に変換して返すメソッドで、Objectクラス（＝事実上の頂点クラス）で定義されている
```ruby
class Product
	attr_reader :name, :price
	
	def initialize(name, price)
		@name = name
		@price = price
	end
end

class DVD < Product
	attr_reader :running_time
	
	def initialize(name, price, running_time)
		super(name, price)
		@running_time = running_time
	end
end

product = Product.new('A great movie', 1000) #=> #<Product:0x0000000005225c18 @name="A great movie", @price=1000>
product.to_s  #=> "#<Product:0x0000000005225c18>"

dvd = DVD.new('An awesome film', 3000, 100) #=> #<DVD:0x0000000004ab1838 @name="An awesome film", @price=3000, @running_time=100>
dvd.to_s  #=> "#<DVD:0x0000000004ab1838>"
```
to_sメソッドは人間が読めるようになっていないので、オーバーライドする

```ruby
class Product
	attr_reader :name, :price
	
	def initialize(name, price)
		@name = name
		@price = price
	end
	
	def to_s
		"name: #{name}, price: #{price}"
	end
end

class DVD < Product
	attr_reader :running_time
	
	def initialize(name, price, running_time)
		super(name, price)
		@running_time = running_time
	end
	
	def to_s
		"#{super}, running_time: #{running_time}"
	end
end

product = Product.new('A great movie', 1000)
product.to_s  #=> "name: A great movie, price: 1000"

dvd = DVD.new('An awesome film', 3000, 100)
dvd.to_s  #=> "name: An awesome film, price: 3000, running_time: 100"
```

### メソッドの公開レベル
以下のような３つの公開レベルがある。
- public
- protected
- private
Rubyの公開レベルはJavaやC#とは少し考え方が異なる

#### publicメソッド
 public メソッドはクラスの外部からでも自由に呼び出せるメソッド。initializeメソッド以外のインスタンスメソッドはデフォルトでpublicメソッドになる。
```ruby
class User
	# デフォルトはpublic
	def hello
		'Hello'
	end
end
user = User.new
# publicメソッドなのでクラスの外部から呼び出せる
user.hello #=> "Hello"
```

#### privateメソッド
 privateメソッドは「クラスの外からは呼び出せず、クラスの内部でのみ使えるメソッド」
Rubyは上から順番に読み込まれる仕様のため、privateキーワードを書くと、そこから下で定義されたメソッドはprivateになる。
```ruby
class User
	# ここから下で定義されたメソッドはprivate
	private
	
	def hello
		'Hello!'
	end
end
user = User.new
# private メソッドなのでクラスの外部から呼び出せない
user.hello #=> NoMethodError (private method `hello' called for #<User:0x00000000051eed58>)
``` 

厳密に言うとprivateメソッドは「レシーバを指定して呼び出すことができないメソッド」になる。
user.helloと書いた場合はuserがhelloメソッドのレシーバになる。しかし、helloメソッドがprivateメソッドであればレシーバを指定できないので、user.helloのように呼び出すとエラーになる。
※privateメソッドもメタプログラミングを利用すればクラスの外部から実行できる。
「privateメソッドはレシーバを指定できない」というルールはクラスの内部でも有効。「クラス内でほかのメソッドを呼び出す場合はselfを付けてもいい」
privateメソッドではself付きで呼び出すとエラーになる。なぜならselfというレシーバを指定してメソッドを呼び出したことになるから。

```ruby
class User
	def hello
		# nameメソッドはprivateなのでselfを付けるとエラーになる
		# selfを省略すればエラーは解消される。
		"Hello, I am #{self.name}."
	end
	
	private
	
	def name
		'Alice'
	end
end
user = User.new
user.hello  #=> NoMethodError (private method `name' called for #<User:0x000000000515df60>)
```

#### privateメソッドはサブクラスでも呼び出せる
他の言語では「privateメソッドはそのクラスの内部でのみ呼び出せる」仕様になっていることがあるが、Rubyの場合は「privateメソッドはそのクラスだけでなく、サブクラスでも呼び出せる」仕様になっている。

```ruby
class Product
	private
	
	# これはprivateメソッド
	def name
		'A great movie'
	end
end

class DVD < Product
	def to_s
		# nameはスーパークラスのprivateメソッド
		"name: #{name}"
	end
end

dvd = DVD.new
dvd.to_s #=> "name: A great movie"
```

#### クラスメソッドをprivateにしたい場合
privateキーワードの下に定義したメソッドはprivateメソッドになるが、実はprivateメソッドになるのはインスタンスメソッドだけ。
クラスメソッドはprivateキーワードの下に定義してもprivateにならない。
```ruby
class User
	private
	
	# クラスメソッドもprivateメソッドになる？
	def self.hello
		'Hello!'
	end
end
# クラスメソッドはprivateメソッドにならない！
User.hello  #=> "Hello!"
```
クラスメソッドをprivateにしたい場合、class << self構文を使う。
```ruby
class User
	class << self
		# class << selfの構文ならクラスメソッドでもprivateが機能する
		private
		
		def hello
			'Hello!'
		end
	end
end
YSer.hello  #=> NameError (uninitialized constant YSer)
```
class << selfを使わない場合、private_classmethodでクラスメソッドの定義後に公開レベルを変更できる。
```ruby
class User
	def self.hello
		'Hello!'
	end
	# 後からクラスメソッドをprivateに変更する
	private_class_method :hello
end
User.hello  #=> NoMethodError (private method `hello' called for User:Class)
```

#### あとからメソッドの公開レベうを変更する場合
```ruby
class User
	# いったんpublicメソッドとして定義する
	def foo
		'foo'
	end
	
	def bar
		'bar'
	end
	
	# fooとbarをprivateメソッドに変更する
	private :foo, :bar
	
	# bazはpublicメソッド
	def baz
		'baz'
	end
end
user = User.new
user.foo  #=> NoMethodError (private method `bar' called for #<User:0x000000000514e9e8>)
user.bar  #=> NoMethodError (private method `bar' called for #<User:0x000000000514e9e8>)
user.baz  #=> "baz" 
```

#### protectedメソッド
protectedメソッドはそのメソッドを定義したクラス自身と、そのサブクラスのインスタンスメソッドからレシーバ付きで呼び出す。
ポイントは「レシーバ付き」でというところです。Rubyの場合、「そのクラス自身とサブクラスから呼び出せる」というだけではprivateメソッドの違いはない。
例えば名前(name)と体重(weight)を持つUserクラスがあったとする。ただし、体重を公開するのは恥ずかしいので外部から取得できるのは名前だけにする。
```ruby
class User
	# weightは外部に公開しない
	attr_reader :name
	
	def initialize(name, weight)
		@name = name
		@weight = weight
	end
	
	# 自分がother_userより重い場合はtrue
    # このままではother_userの体重(weight)は取得できないのでエラーになる。
	def heavier_than?(other_user)
		other_user.weight < @weight
	end
end

alice = User.new('Alice', 50)
bob = User.new('Bob', 60)
# AliceはBobのweightを取得できない
alice.heavier_than?(bob)  #=> NoMethodError (undefined method `weight' for #<User:0x00000000051fe348 @name="Bob", @weight=60>)
```
weightメソッドをprotectedメソッドにする
```ruby
class User
	# weightは外部に公開しない
	attr_reader :name
	
	def initialize(name, weight)
		@name = name
		@weight = weight
	end
	
	# 自分がother_userより重い場合はture
	def heavier_than?(other_user)
		other_user.weight < @weight
	end
	
	protected
	
	# protectedメソッドなので同じくらすかサブクラスであればレシーバ付きで呼び出せる
	def weight
		@weight
	end
end
alice = User.new('Alice', 50)
bob = User.new('Bob', 60)

# 同じクラスのインスタンスメソッド内であればweightが呼び出せる
alice.heavier_than?(bob)  #=> false
bob.heavier_than?(alice)  #=> true

# クラスの外ではweightは呼び出せない
alice.weight	#=> NoMethodError (protected method `weight' called for #<User:0x000000000526eaf8 @name="Alice", @weight=50>)
```
単純なゲッターメソッドであれば、次のようにweightメソッドだけをあとからprotectedメソッドに変更したほうがシンプル
```ruby
class User
	# 一旦publicメソッドとしてweightを定義する
	attr_reader :name, :weight
	# weightのみ、あとからprotectedメソッドに変更する
	protected :weight
	
	def initialize(name, weight)
		@name = name
		@weight = weight
	end
	
	def heavier_than?(other_user)
		other_user.weight < @weight
	end
end
alice = User.new('Alice', 50)
bob = User.new('Bob', 60)
alice.heavier_than?(bob)
bob.heavier_than?(alice)
```

#### Column 継承したら同名のインスタンス変数に注意
インスタンス変数もスーパークラスとサブクラスで共有されるため、スーパークラスの実装を知らずに偶然同じ名前のインスタンス変数を定義するとバグの原因になる。
以下のコードは極端な例だが、@secondというインスタンス変数が偶然スーパークラスとサブクラスでかぶってしまったために、サブクラスでnumberメソッドを呼び出すと意図しない結果が返ってくる
```ruby
class Parent
	def initialize
		@first = 1
		@second = 2
		@third = 3
	end
	
	# 毎回"1.2.3"という文字列が変えるはず（？）
	def number
		"#{@first}.#{@second}.#{@third}"
	end
end
class Child < Parent
	def initialize
		super
		@hour = 6
		@minite = 30
		# 偶然スーパークラスと同じ名前のインスタンス変数を使ってしまった!
		@second = 59
	end
	
	def time
		"#{@hour}:#{@minite}:#{@second}"
	end
end
parent = Parent.new
parent.number #=> "1.2.3"

child = Child.new
child.time  #=> "6:30:59"

# @secondが上書きされているので、意図しない結果になってしまった！
child.number  #=> "1.59.3"
```

### 定数についてもっと詳しく
定数はクラスの外部から直接参照することも可能。クラス外部から定数を参照する場合は次のように書く
`クラス名::定数名`
```ruby
class Product
	DEFAULT_PRICE = 0
end

Product::DEFAULT_PRICE  #=> 0
```

定数を暮らす外部から参照させたくない場合はprivate_constantで定数名を指定する。ですが、Rubyの場合なにか特別な理由がない限りわざわざprivateにすることは少ないと思う。
```ruby
class Product
	DEFAULT_PRICE = 0
	#定数をprivateにする
	private_constant :DEFAULT_PRICE
end

# privateなのでクラス外部からの参照はできない
Product::DEFAULT_PRICE  #=> NameError (private constant Product::DEFAULT_PRICE referenced)
```
Rubyではアルファベット大文字[A-Z]で始まる識別子は定数。

#### 定数と再代入
Rubyの定数は再代入が可能。後から定数の値を書き換えることができる。
```ruby
class Product
	DEFAULT_PRICE = 0
	# 再代入して定数の値を書き換える
	DEFAULT_PRICE = 1000
end

# 再代入後の値が返る
Product::DEFAULT_PRICE  #=> 1000

# クラスの外部からでも再代入が可能
Product::DEFAULT_PRICE = 3000

Product::DEFAULT_PRICE  #=> 3000
```
クラス外部からの再代入を防ぎたい場合はfreeze(凍結）します。
```ruby
# クラスを凍結する
Product.freeze

# freezeすると変更できなくなる
Prodcut::DEFAULT_PRICE = 5000
```
Rubyのばあい、普通は定数を上書きする人はいないだろうということで、わざわざクラスをfreezeさせることは少ないと思われる。同様にクラス内でもfreezeを呼べば再代入を防げるが、そのあとでメソッドの定義もできなくなり、デメリットが大きいので普通はしない.
```ruby
class Product
	DEFAULT_PRICE = 0
	# freezeすれば再代入を防止できるが、デメリットが大きいので普通はしない
	freeze
	DEFAULT_PRICE = 1000  #FrozenError (can't modify frozen #<Class:Product>)
end
```

#### 定数はミュータブルなオブジェクトに注意する
ミュータブルなオブジェクトであれば定数の値を返ることができます。ミュータブルなオブジェクトは、例えば文字列(String)や配列(Array)、ハッシュ(Hash)など。

```ruby
class Product
	NAME = 'A product'
	SOME_NAME = ['Foo', 'Bar', 'Baz']
	SOME_PRICE = { 'Foo' => 1000, 'Bar' => 2000, 'Baz' => 3000 }
end

# 文字列を破壊的に大文字に変更する
Product::NAME.upcase!
Product::NAME  #=> "A PRODUCT"

# 配列に新しい要素を追加する
Product::SOME_NAME << 'Hoge'
Product::SOME_NAME  #=> ["Foo", "Bar", "Baz", "Hoge"]

# ハッシュに新しいキーと値を追加する
Product::SOME_PRICE['Hoge'] = 4000
Product::SOME_PRICE  #=> {"Foo"=>1000, "Bar"=>2000, "Baz"=>3000, "Hoge"=>4000}
```
上のコードは定数を直接変更しているので見た目にも定数を変更しているということが明らか。定数の値を変数に代入してしまうと定数を変更していることに気づきにくい
```ruby
class Product
	SOME_NAMES = ['Foo', 'Bar', 'Baz']
	def self.names_without_foo(names = SOME_NAMES)
		# namesがデフォルト値だと、以下のコードは定数のSOME_NAMESを破壊的に変更していることになる
		names.delete('Foo')
		names
	end
end

Product.names_without_foo  #=> ["Bar", "Baz"]

# 定数の中身が変わってしまった！
Product::SOME_NAMES        #=> ["Bar", "Baz"]
```
こうした事故を防ぐために、定数の値をfreezeする。こうすると定数に対して破壊的な変更ができなくなる。
```ruby
class Product
	# 配列を凍結する
	SOME_NAMES = ['Foo', 'Bar', 'Baz'].freeze
	def self.names_without_foo(names = SOME_NAMES)
		# freezeしている配列にたいしては破棄的な変更はできない
		names.delete('Foo')
		names
	end
end
Product.names_without_foo 
#=> FrozenError (can't modify frozen Array)
```
しかしこれでも不完全な状態。配列やハッシュをfreezeすると配列やハッシュそのものへの変更はは防ぐが、配列やハッシュの各要素はfreezeしない。よって愚痴のコードを書くと定数の内容は変更される。
```ruby
class Product
	# 配列はfreezeされるが中身の文字列はfreezeされない
	SOME_NAMES = ['Foo', 'Bar', 'Baz'].freeze
end
# 1番目の要素を破壊的に大文字に変更する
Product::SOME_NAMES[0].upcase!
# 1番目の要素の値が変わった！！
Product::SOME_NAMES  #=> ["FOO", "Bar", "Baz"]
```
これを防ぐには各要素の値も別途freezeする必要がある。
```ruby
class Product
	# 中身の文字列をfreezeする
	SOME_NAMES = ['Foo'.freeze, 'Bar'.freeze, 'Baz'.freeze].freeze
end
# 今度は中身もfreezeしているので破壊的な変更はできない
Product::SOME_NAMES[0].upcase!
#=> FrozenError (can't modify frozen String)
```
なお、つぎのようにmapメソッドを使うと、freezeを何度もかかずに済む。
```ruby
class Product
	# mapメソッドで各要素をfreezeし、最後にmapメソッドの戻り値の配列をfreezeする
	SOME_NAMES = ['Foo', 'Bar', 'Baz'].map(&:freeze).freeze
end
Product::SOME_NAMES[0].upcase!
```
一方、イミュータブルなオブジェクトはfreezeする必要がない。数値やシンボル、true/falseなどは破壊的に変更することはできない。
```ruby
class Product
	# 数値やシンボル、true/falseはfreeze不要（してもかまわないが、意味がない)
	SOME_VALUE = 0
	SOME_TYPE = :foo
	SOME_FLAG = true
end
```

### さまざまな種類の変数

#### クラスインスタンス変数
インスタンス変数は@から始まる変数……。
```ruby
class Product
	@name = 'Product'
	def self.name
		@name
	end
	
	def initialize(name)
		@name = name
	end
	
	# attr_reader :nameでもいいが、@nameの中身を意識するためにあえてメソッドを定義する
	def name
		@name
	end
end

Product.name #=> "Product"

product = Product.new('A great movie')
product.name #=> "A great movie"
Product.name #=> "Product"
```
@nameが4箇所登場するが、実は2種類の@nameに分かれる。1つはインスタンス変数の@nameで、もうひとつはクラスインスタンス変数の@nameです。
以下にわかりやすくコメントで変数を記入。
```ruby
class Product
	# クラスインスタンス変数
	@name = 'Product'

	def self.name
		# クラスインスタンス変数
		@name
	end
	
	def initialize(name)
		# インスタンス変数
		@name = name
	end
	
	def name
		# インスタンス変数
		@name
	end
end
```
インスタンス変数は継承関係に応じてスーパークラスとサブクラスで変数の内容が共有されるが、クラスインスタンス変数はスーパークラスとサブクラスでそれぞれ別々に内容が管理される。


#### クラス変数
クラスメソッド内でもインスタンスメソッド内でも共有され、なおかつスーパークラスとサブクラスでも共有される変数も存在する。それがクラス変数。
@@some_valueのように、変数名の最初に@を2つ重ねる。
```ruby
class Product
	@@name = 'Product'
	
	def self.name
		@@name
	end
	
	def initialize(name)
		@@name = name
	end
	
	def name
		@@name
	end
end

class DVD < Product
	@@name = 'DVD'
	
	def self.name
		@@name
	end
	
	def upcase_name
		@@name.upcase
	end
end

# DVDクラスを定義したタイミングで@@nameが"DVD"に変更される
Product.name  #=> "DVD"
DVD.name      #=> "DVD"

product = Product.new('A great movie')
product.name  #=> "A great movie"

# Product.newのタイミングで@@nameが"A great movie"に変更される
Product.name  #=> "A great movie"
DVD.name      #=> "A great movie"

dvd = DVD.new('An awesome film')
dvd.name         #=> "An awesome film"
dvd.upcase_name  #=> "AN AWESOME FILM"

# DVD.newのタイミングで@@nameが"An awesome film"に変更される
product.name  #=> "An awesome film"
Product.name  #=> "An awesome film"
DVD.name      #=> "An awesome film"
```
クラス変数は小さなプログラムでは必要になることは少ないが、ライブラリ(gem)の設定情報(config値)を格納する場合などに使われる。


#### グローバル変数と組み込み変数
グローバル変数は$some_valueのように、$で変数名を始める.グローバル変数はクラスの内部、外部を問わず、プログラムのどこからでも変更、参照が可能。
```ruby
# グローバル変数の宣言と値の代入
$program_name = 'Awesome program'

# グローバル変数に依存するクラス
class Program
	def initialize(name)
		$program_name = name
	end
	
	def self.name
		$program_name
	end
	
	def name
		$program_name
	end
end

# $program_nameにはすでに名前が代入されている
Program.name #=> "Awesome program"

program = Program.new('Super program')
program.name  #=> "Super program"

# Program.newのタイミングで$program_nameが"Super program"に変更される
Program.name   #=> "Super program"
$program_name  #=> "Super program"
```

### ７．１０　クラス定義やRubyの言語仕様に関する高度な話題

#### エイリアスメソッドの定義
エイリアスメソッドを定義する場合はaliasキーワードを呼び出す
```ruby
class User
	def hello
		'Hello!'
	end
	
	# helloメソッドのエイリアスメソッドとしてgreetingを定義する
	alias greeting hello
end
```

#### メソッドの削除
頻繁に使われないが、メソッドの定義をあとから削除することもできる。
Objectクラスのfreezeメソッドを削除するコード例
```ruby
class User
	# freezeメソッドの定義を削除する
	undef freeze
end
user = User.new
# freezeメソッドを呼び出すとエラーになる
user.freeze  #NoMethodError (undefined method `freeze' for #<User:0x0000000004d104f8>)
```

#### ネストしたクラスの定義
クラスを定義する場合、クラスの内部に別のクラスを定義することができる。
クラスの内部に定義したクラスは次のように::を使って参照できる
`外側のクラス::内側のクラス`

```ruby
class User
	class BloodType
		attr_reader :type
		
		def initialize(type)
			@type = type
		end
	end
end

blood_type = User::BloodType.new('B')
blood_type.type  #=> "B"
```

**Column クラスの可視性について**  
プログラミング言語によってはkら牛に対してもpublicやprivateのような可視性を設定できるものがある。
ですが、Rubyではクラス構文にpublicやprivateのようなキーワードを付けることはできない。定義されたクラスは全てpublicになります。
```ruby
class User
	# このようなクラス定義はエラーになる
	private class BloodType
		# 省略
	end
end
#=> TypeError (nil is not a symbol nor a string)
```


#### 演算子の挙動を独自に指し定義ｓるう
Rubyでは=で終わるメソッドを定義することができる。
```ruby
class User
	# =で終わるメソッドを定義する
	def name=(value)
		@name = value
	end
end

user = User.new
# 変数に代入するような形式でname=メソッドを呼び出せる
user.name = 'Alice'
```
Rubyでは一見演算子をつかっているように見えて実際はメソッドとして定義されているものがある。それらはクラスごとに再定義することができる。
`| ^ & <=> == === =~ > >= < <= << >>`
`+ - * /  %  **  ~  +@  -@ [] []= ! != !~`
以下は再定義できない。
`=  ?:  ..  ... not &&  and  ||  or  ::`
例として、==を再定義してみる。次のような商品（Product）クラスがあったとする
```ruby
class Product
	attr_reader :code, :name
	
	def initialize(code, name)
		@code = code
		@name = name
	end
end
```
codeは商品コードでユニークな値が割り振られ、同じ商品コードであれば同じ商品だと判断するという要件があったとする。

```ruby
# aとcが同じ商品コード
a = Product.new('A-0001', 'A great movie')
b = Product.new('B-0001', 'An awesome film')
c = Product.new('A-0001', 'A great movie')

# == がこのように動作してほしい
a == b #=> false
a == c #=> true
#しかし、実際 a == cはfalseになる
```
スーパークラスのオブジェクトクラスでは、 == はobject_idが一致したときにtrueを返す仕様になっている。
== を再定義（オーバーライド）
```ruby
class Product
	attr_reader :code, :name
	
	def initialize(code, name)
		@code = code
		@name = name
	end
	
	def ==(other)
		if other.is_a?(Product)
			# 商品コードが一致すれば同じProductとみなす
			code == other.code
		else
			# otherがProductでなければ常にfalse
			false
		end
	end
end

a = Product.new('A-0001', 'A great movie')
b = Product.new('B-0001', 'An awesome film')
c = Product.new('A-0001', 'A great movie')

# 商品コードが一致すればtrueになる
a == b #=> false
a == c #=> true

# Product意外の比較はfalse
a == 1  #=> false
a == 'a' #=> false

```


#### 等値を判断するメソッドや演算子を理解する
if文などで同じ値かどうかを比較する場合は==を使うことが多いですが、Rubyでは等値を判断するためのメソッドや演算子が他にもある。具体的には以下の４つ

- equal?
- ==
- eql?
- ===

equal?メソッド意外は要件に合わせて再定義することが可能。

**■equal?**  
equal?メソッドはobject_idが等しい場合にtrueを返す。つまり、まったく同じインスタンスかどうかを判断する場合に使う。なので、equal?メソッドは再定義できない。
```ruby
a = 'abc'
b = 'abc'
a.equal?(b)  #=> false

c = a
a.equal?(c)  #=> true
```

**■==**  
 == はオブジェクトの内容が等しいかどうかを判断する。1 == 1.0がtrueになるように、データ型が違っても人間の目でみて自然であればtrueを返すように再定義することがある。
`1 == 1.0  #=> true `

**■eql?**  
 eql?メソッドはハッシュのキーとして２つのオブジェクトが等しいかどうかを判断する。==の結果をそのまま返せば十分なケースも多いが、==では等値と見なしてもハッシュのキーとしては異なる値として扱いたい場合は、eql?メソッドにその要件を定義する.
たとえばRubyの標準クラスでいうと、1 == 1.0はtrueであっても、1と1.0を異なるキーとして扱います。これは1.eql?(1.0)がfalseを返すように定義されている。
```ruby
# ハッシュ上では1と1.0は別々のキーとして扱われる
h = { 1 => 'Integer', 1.0 => 'Float'}
h[1]    #=> "Integer"
h[1.0]  #=> "Float"

# 異なるキーとして扱われるのは、eqlメソッドで比較したときにfalseになるため
1.eql?(1.0)  #=> false
```
 なお、eql?メソッドを再定義した場合は、「a.eql?(b)が心なら、a.hash == b.hashも真」となるようにhashメソッドｗも再定義する必要がある。
```ruby
a = 'japan'
b = 'japan'
# eql?が真なら、hash値も同じ
a.eql?(b)  #=> true
a.hash   #=> 841189677
b.hash   #=> 841189677

c = 1
d = 1.0
# eql?が偽なら、hash値も異なる
c.eql?(d)  #=> false
c.hash  #=> 98038192
d.hash  #=> -1138447101
```

**■===**  
 ===はおもにcase文のwhen節で使われます。たとえばcase文では正規表現を使って次のような条件が書ける。
```ruby
text = '03-1234-5678'

case text
when /^\d{3}-\d{4}$/
	puts '郵便番号です'
when /^\d{4}\/\d{1,2}\/\d{1,2}$/
	puts '日付です'
when /^\d+-\d+-\d+$/
	puts '電話番号です'
end
#=> 電話番号です
```
このコードを実行すると内部的には
` /^d{3}-\d{4}$/  === text` 
や
` /^\d{4}\/\d{1,2}\/\d{1,2} === text`
のように、"when節のオブジェクト === case節のオブジェクト"の結果を評価している。(左辺がwhen節のオブジェクトである点に注意）
 StringクラスやArrayクラスもClassクラスのインスタンスであり、Classクラスは===を再定義しているので、次のようなcase文を書いてオブジェクトのデータ型(所属するクラス）を識別することができます。
```ruby
value = [1, 2, 3]
 
# 内部的には String === value, Array === value, Hash === valueの結果が評価されている
case value
when String
	p '文字列です'
when Array
	p '配列です'
when Hash
	p 'ハッシュです'
end
#=> "配列です"
```

#### オープンクラスとモンキーパッチ
 Rubyはクラスの継承に制限がない。StringクラスやArrayクラスなど、組み込みらぶらりのクラスであっても継承して独自のクラスを定義することができる。
```ruby
# Stringクラスを継承した独自クラスを定義する
class MyString < String
	# Stringクラスを拡張するためのコードを書く
end
s = MyString.new('Hello')
s        #=> "Hello"
s.class  #=> "MyString"

# Arrayクラスを継承した独自クラスを定義する
class MyArray < Array
	# Arrayクラスを拡張するためのコードを書く
end
a = MyArray.new()
a << 1
a << 2
a       #=> [1, 2]
a.class #=> MyArray
``` 
 それだけでなく、定義済みのクラスそのものにメソッドを追加したり、メソッドの定義を上書きしたりすることもできる。Rubyのクラスは変更に対してオープンなので、「オープンクラス」と呼ばれることもある。
 以下はStringクラスにshuffleという独自のメソッドを追加する例
```ruby
class String
	# 文字列をランダムにシャッフルする
	def shuffle
		chars.shuffle.join
	end
end

'Hello, I am Alice'.shuffle
#=> "ml eIcl elAo Ha,i"
```
たとえば、Railsではオープンクラスを積極的に活用し、標準のRubyにはないさまざまな便利メソッドを独自に定義している。
```ruby
# 文字列をキャメルケースからスネークケースに変換する
'MyString'.underscore  #=> "my_string"

# レシーバが引数の配列に含まれていればtrueを返す
numbers = [1, 2, 3]
2.in?(numbers) #=> true
5.in?(numbers) #=> false
```
新しいメソッドを追加するだけでなく、既存のメソッドを上書きすることもできる。オーバーライドで自分が期待する挙動に変更することを「モンキーパッチ」と呼ぶ。多くの場合、属性の名前は名詞になっている。
以下はそのモンキーパッチの例
```ruby
# 以下のUserクラスは外部ライブラリで定義されている想定
class User
	def initialize(name)
		@name = name
	end
	def hello
		"Hello, #{@name}!"
	end
end

# モンキーパッチをあてる前の挙動を確認する
user = User.new('Alice')
user.hello  #=> "Hello, Alice!"

# helloメソッドにモンキーパッチをあてて独自の挙動をもたせる
class User
	def hello
		"#{@name}さん、こんにちは！"
	end
end

# メソッドの定義を上書きしたのでhelloメソッドの挙動が変わっている
user.hello  #=> "Aliceさん、こんにちは！"
```
さらに応用バージョンとして、既存のメソッドをエイリアスメソッドとして残し、上書きしたメソッドの中で既存のメソッドを再利用することもできる
```ruby
class User
	def initialize(name)
		@name = name
	end
	def hello
		"Hello, #{@name}!"
	end
end

# モンキーパッチをあてるためにUserクラスを再オープンする
class User
	# 既存のhelloメソッドはhello_originalとして呼び出せるようにしておく
	alias hello_original hello
	
	# helloメソッドにモンキーパッチをあてる
	# (もともと実装されていたhelloメソッドも再利用する)
	def hello
		"#{hello_original}じゃなくて、#{@name}さん、こんにちは！"
	end
end

# モンキーパッチをあてたhelloメソッドの挙動を確認する
user = User.new('Alice')
user.hello  #=> => "Hello, Alice!じゃなくて、Aliceさん、こんにちは！"
user.hello_original #=> "Hello, Alice!"
```
なお、エイリアスメソッドを定義してからモンキーパッチをあてる方法はモジュールとprependを使って書き換えることもできる。

**Column オープンクラスやモンキーパッチの弊害**  
オープンクラスやモンキーパッチは強力ですが、メソッドを不適切に上書きしてプログラム全体の動きがおかしくなったり、ライブラリのバージョンアップで整合性が取れなくなり、よきせぬエラーが発生したりといったことが発生する。
最初に検討するさい、オープンクラスやモンキーパッチに頼らずに要件を満たすコードがかけないか検討することが大切。
また、既存クラスの拡張をするにしても、有効範囲を限定できるrefinementsを使って影響範囲を限定することもできる.
Rubyの生みの親まともとひゆきひろ氏は「大いなる力には、大いなる責任が伴うことを忘れてはいけない」と語っている。


#### 特異メソッド
　Rubyはオープンクラスやモンキーパッチで既存クラスを拡張できるが、さらに、オブジェクト単位で挙動を変えることができる。
```ruby
alice = 'I am Alice.'
bob = 'I am Bob.'

# aliceのオブジェクトにだけ、shuffleメソッドを定義する
def alice.shuffle
	chars.shuffle.join
end

# aliceはshuffleメソッドを持つが、bobは持たない
alice.shuffle  #=> "Aema lcI .i"
bob.shuffle    #=> NoMethodError (undefined method `shuffle' for "I am Bob.":String)
```
"オブジェクト.メソッド名"という形でメソッドを定義する。このように特定のオブジェクトにだけ紐づくメソッドのことを特異メソッドと呼ぶ（英語ではsingletonメソッドやeigenメソッドと呼ばれる）
ただし、数値やシンボルだけはRubyの実装上の制約により、特異メソッドを定義できない。
```ruby
n = 1
def n.foo
	'foo'
end
#=> TypeError (can't define singleton)

sym = :alice
def sym.bar
	'bar'
end
#=> TypeError (can't define singleton)
```
なお、特異メソッドは次のような方法で定義することもできる
```ruby
alice = 'I am Alice.'
# aliceというオブジェクトに特異メソッドを追加するもうひとつの方法
class << alice
	def shuffle
		chars.shuffle.join
	end
end
alice.shuffle  #=> "ac.mAlI  ei"
```

#### クラスメソッドは特異メソッドの一種
クラスメソッドは特異メソッドの定義方法と似ている。
```ruby
# クラスメソッドを定義するコード例
class User
	def self.hello
		'Hello.'
	end
	
	class << self
		def hi
			'Hi.'
		end
	end
end

# 特異メソッドを定義するコード例
alice = 'I am alice'

def alice.hello
	'Hello'
end

class << alice
	de hi
		'Hi'
	end
end	
```
クラスメソッドも特異メソッドも定義方法が2つある。Rubyで便宜上クラスメソッドと読んでいるものは、実際は特定のクラスの特異メソッドだから。
ちなみに、クラスメソッドは以下のようなコードで定義することができる。このほうが変数に特異メソッドを定義する構文によりい近いので、クラスメソッドが特異メソッドであることをイメージしやすい。
```ruby
class User
end

# クラス構文の外部でクラスメソッドを定義する方法１
def USer.hello
	'Hello'
end

# クラス構文の外部でクラスメソッドを定義する方法２
class << User
	def hi
		'Hi.'
	end
end

User.hello #=> "Hello."
user.hi    #=> "Hi."
```
RubyではStringやUserのようなクラスもオブジェクトなので、クラス（というオブジェクト）に特異メソッドを定義するとクラスメソッドのように見えるというのが性格な説明になる。
ちなみにRubyのAPIドキュメントでもクラスメソッドという用語は登場せず、特異メソッドとして説明されている。

#### ダックタイピング
　JavaやC$のような静的型付け言語からやってきた人は、抽象クラスやインターフェースといった昨日をRubyで探すかもしれないが、Rubyは動的型付け言語なので、そういった機能はない。
　一方、動的型付け言語では実行時にそのメソッドが呼び出せるかどうかを判断し、呼び出せないときにエラーが起きる。Rubyでは「コードを実行する瞬間に、そのメソッドが呼び出せるか否か」であって、「そのオブジェクトのクラス（データ型）がなにか」ではない。
```ruby
def display_name(object)
	puts "Name is <<#{object.name}>>"
end	

class User
	def name
		'Alice'
	end
end

class Product
	def name
		'A great movie'
	end
end

# USerクラスとProductクラスはお互いに無関係なクラスだが、display_nameメソッドは何も気にしない
user = User.new
display_name(user)   #=> Name is <<Alice>>

product = Product.new
display_name(product) #=> Name is <<A great movie>>
```
このように、オブジェクトのクラスが何であろうとそのメソッドが呼び出せれば良しとするプログラミングスタイルのことを「ダックタイピング(duck typing)」と呼ぶ。多くの場合、属性の名前は名詞になっている。
「もしもそれがアヒルのように歩き、アヒルのように泣くのなら、それはアヒルである」という言葉に由来するプログラミング用語。
この考え方に基づくと、静的型付け言語でよく見かける具象クラスと抽象クラスのような区別もなくなる。
```ruby
class Product
	def initialize(name, price)
		@name, @price = name, price
	end
	
	def display_text
		# stock?メソッドはサブクラスで必ず実装してもらう想定
		stock = stock? ? 'あり' : 'なし'
		"商品名： #{@name} 価格： #{@price}円 在庫： #{stock}"
	end
end

class DVD < Product
	# 在庫があればtrueを返す
	def stock?
		# （DBに問い合わせる処理が実装されるが省略）
		true
	end
end

product = Product.new('A great film', 1000)
# スーパークラスはstock?メソッドを持たないのでエラーが起きる
product.display_text  #=> NoMethodError (undefined method `stock?' for #<Product:0x0000000005104708 @name="A great film", @price=1000>)

dvd = DVD.new('An awesome film', 3000)
# サブクラスはstock?メソッドを持つのでエラーが起きない
dvd.display_text  #=> "商品名： An awesome film 価格： 3000円 在庫： あり"
```
Producrtクラスが抽象クラスでDVDクラスが具象クラスだと見分ける構文はない。
なので、Productクラス内でstock?メソッドを定義し、わかりやすいエラーメッセージを表示させる手法をとることがある。
```ruby
class Product
	def initialize(name, price)
		@name, @price = name, price
	end
	
	def display_text
		stock = stock? ? 'あり' : 'なし'
		"商品名： #{@name}, 価格： #{@price}, 在庫： #{stock}"
	end
	
	def stock?
		# 「サブクラスでstock?メソッドを実装すること」というメッセージとともにエラーを発生させる
		raise 'Must implement stock? in sbuclass.'
	end
end
product = Product.new('A great film', 1000)
product.display_text #=>RuntimeError (Must implement stock? in subclass)
```

**Column メソッドの有無を調べるrespond_to?**  
  オブジェクトのクラスを確認する場合はinstance_of?メソッドやis_a?メソッドを使う。一方、オブジェクトに対して特定のメソッド呼び出しが可能化確認すうｒ場合はrespond_to?メソッドを使う。一方、オブジェクトに対して特定のメソッド呼び出しが可能化確認すうｒ場合はrespond_to
```ruby
s = 'Aclice'

# Stringクラスはsplitメソッドを持つ
s.respond_to?(:split) #=> true

# nameメソッドは持たない
s.respond_to?(:name)  #=> false
```
メソッドをもっているかどうかで条件分岐させることができる。普通はコード量やパフォーマンスの面でも都合が悪いので確認しないが、プログラムの設計上、さまざまなオブジェクトを受け取る可能性がある場合はrespond_to?メソッドが役立つ
```ruby
def display_name(object)
	if object.respond_to?(:name)
		# nameメソッドが呼び出せる場合
		puts "Name is <<#{object.name}>>"
	else
		# nameメソッドが呼び出せない場合
		puts 'No name.'
	end
end
```

**Column Rubyでメソッドのオーバーロード**  
静的型付け言語ではオーバーロード（多重定義）という機能がある。引数のデータ型や個数の違いにより同じ名前のメソッドを複数定義できる。
Rubyではオーバーロードという考え方はない。が、オーバーロードと同じような仕組みは実現できる。
```ruby
def add_ten(n)
	# nが整数意外の場合にも対応するためto_iで整数に変換する
	n.to_i + 10
end

# 整数を渡す
add_ten(1)  #=> 11

# 文字列やnilを渡す
add_ten('2')  #=> 12
add_ten(nil)  #=> 10

# 引数にデフォルト値を付ける
def add_numbers(a = 0, b = 0)
	a + b
end

# 引数の個数はゼロでも1個でも2個でもいい
add_numbers       #=> 0
add_numbers(1)    #=> 1
add_numbers(1, 2) #=> 3
```


## 第8章　モジュールを理解する

### イントロダクション
Rubyにはクラスのようでクラスでないモジュールと呼ばれる仕組みがある。

#### この章の例題：deep_freezeメソッド
　Rubyの場合、ミュータブルなオブジェクトを定数に設定した場合はそのオブジェクトをfreeze（凍結）しないと破壊的な変更ができる。
```ruby
class Team
	# 配列をfreezeして要素の追加や削除を禁止する
	COUNTRIES = ['Japan', 'US', 'India'].freeze
end

# しかし、配列やハッシュの場合、内部の要素もすべてfreezeしないと変更される恐れがある。
class Team
	COUNTRIES = ['Japan'.freeze, 'US'.freeze, 'India'.freeze].freeze
end
```
 配列やハッシュのすべての要素を毎回freezeするのは面倒。deep_freezeメソッドを作成し、配列やハッシュ自身と内部の全要素をfreezeできるようにするメソッドを作成する。
```ruby
class Team
	COUNTRIES = deep_freeze(['Japan', 'US', 'India'])
end
# 配列自身と配列の全要素がfreezeされている
Team::COUNTRIES.frozen?
Team::COUNTRIES.all? { |country| country.frozen? }

class Bank
	CURRENCIES = deep_freeze({'Japan' => 'yen', 'US' => 'dollar', 'India' => 'rupee' })
end
# ハッシュ自身とハッシュの全要素（キーと値）がfreezeされている
Bank::CURRENCIES.frozen?
Bank::CURRENCIES.all? { |key,value| key.frozen? && value.frozen? } 
```

### モジュールの概要

#### モジュールの用途
モジュールは以下のような等とで使われる。
- 継承を使わず、クラスにインスタンスメソッドを追加する、もしくは上書きする（ミックスイン）
- 複数のクラスに対して共通の怪異メソッド（クラスメソッド）を追加する（ミックスイン）
- クラス名や定数名の衝突を防ぐために名前空間を作る
- 関数的メソッドを定義する
- シングルトンオブジェクトのように扱って設定値などを保持する。

#### モジュールの定義
モジュールは以下のような構文で定義する。
```ruby
# helloメソッドを持つGreeterモジュールを定義
module Greeter
	def hello
		'hello'
	end
end
```
クラスと似ているし、moduleの部分をclassに変えればクラス定義と全く同じ構文になる。しかし、いかのような特徴がある。
- モジュールからインスタンスを作成することはできない。
- ほかのモジュールやクラスを継承することはできない
実際、モジュールで上記のことをやろうとするとエラーになる。
```ruby
# モジュールのインスタンスは作成できない
greeter = Greeter.new  #=> NoMethodError (undefined method `new' for Greeter:Module)

# ほかのモジュールを継承して新しいモジュールを作成することはできない
module AwesomeGreeter < Greeter
end
#=> SyntaxError ((irb):82: syntax error, unexpected '<')
```

### モジュールのミックスイン（includeとextend）

#### モジュールをクラスにincludeする
Rubyでは単一継承を採用している。つまり1つのクラスは１つのスーパークラスしか持てない。
しかし、is-aの関係にはなくても、複数のクラスにまたがって同じような機能が必要になるケースは存在する。
```ruby
class Product
	def title
		log 'title is called.'
		'A great movie'
	end
	
	private
	
	def log(text)
		# 本来であれば標準ライブラリのLoggerクラスなどを使うべきだが、簡易的にputsで済ませる
		puts "[LOG] #{text}"
	end
end

class User
	def name
		log 'name is called.'
		'Alice'
	end
	
	private
	
	# このメソッドの定義はProductクラスのlogメソッドとまったく同じ
	def log(text)
		puts "[LOG] #{text}"
	end
end

product = Product.new
product.title
#=> [LOG] title is called.
#   "A great movie"

user = User.new
user.name
#=> [LOG] name is called.
#=> "Alice"
```
コードが重複しているからといって、安易に継承を使ってはいけない。
「製品はユーザである」または「ユーザは製品である」という関係(is-aの関係)が成り立たないのであれば、継承の利用は避けるべき。
継承は使えないが、「ログを出力する」という共通の機能は持たせたい、そんなときに選択肢として挙がるのがモジュール。
```ruby
# ログ出力用のメソッドを提供するモジュール
# 「ログ出力できる(log + able)」という意味でLoggableという名前を付けた
module Loggable
	# logメソッドはprivateにする
	private
	def log(text)
		p "[LOG] #{text}"
	end
end

class Product
	# 上で作ったモジュールをincludeする
	include Loggable
	
	def title
		# logメソッドはLoggableモジュールで定義したメソッド
		log 'name is called.'
		'A great movie'
	end
end

class User
	# こちらも同じようにincludeする
	include Loggable
	
	def name
		# Loggableモジュールのメソッドが使える
		log 'name is called.'
		'Alice'
	end
end

product = Product.new
product.title
#=> "[LOG] name is called."
#=> "A great movie"

user = User.new
user.name
#=> "[LOG] name is called."
#=> "Alice"

# このコードだと、logメソッドはpublicメソッドなので、クラスの外から呼び出せる
product.log 'public??'
```
このようにモジュールを暮らすにincludeして機能を追加することをミックスインと言う。
ミックスインにより多重継承に似た仕組みを実現している。

#### モジュールをextendする
モジュールをクラスにミックスインするもう一つの方法としてextendがある。extendを使うと、モジュール内のメソッドをそのクラスの特異メソッド（つまりクラスメソッド）にすることができる。
```ruby
# モジュールの定義はincludeするときと同じ
module Loggable
	def log(text)
		p "[LOG] #{text}"
	end
end

class Product
	# Loggableモジュールのメソッドを特異メソッド（クラスメソッド）としてミックスインする
	extend Loggable
	
	def self.create_products(names)
		# logメソッドをクラスメソッド内で呼び出す
		# (つまりlogメソッド自体もクラスメソッドになっている)
		log 'create_products is called'
		# ほかの実装は省略
	end
	
	def name
		log 'name is called'
		'A great movie'
	end
end

# クラスメソッド経由でlogメソッドが呼び出される
Product.create_products([])

# Productクラスのクラスメソッドとして直接呼び出すことも可能
Product.log('Hello.')
```
ちなみにクラス構文の直下はselfがそのクラス自身を表すためクラス構文の直下でextendしたメソッド（クラスメソッド）を使うことができる。
```ruby
class Product
	extend Loggable
	
	# logメソッドをクラス構文の直下で呼び出す
	# (クラスが読み込まれるタイミングで、このlogメソッドも実行される)
	log 'Defined Product class.'
end

```

### 例題：deep_freezeメソッドの作成
 配列やハッシュの各要素すべてを凍結するメソッドを作る。特定のクラスだけでなくさまざまなクラスで呼べるようにするという要件がある。
 ただし、プログラムを複雑にしないため、以下の制限事項がある。
- deep_freezeメソッドの引数は配列または全要素（キーと値）がfreezeされている。
- 引数の配列やハッシュはフラットな構造にする（配列やハッシュがネストするケースは考慮しない）

#### 実装の方針を検討する
 さまざまなクラスから呼び出せるようにするため、モジュールを作成してそこにdeep_freezeメソッドを実装する。
```ruby
module DeepFreezable
	def deep_freeze(array_or_hash)
		# deep_freezeメソッドの実装
	end
end
```
このモジュールをTeamクラスやBankクラスでミックスイン（extend）すれば、どちらのクラスでもdeep_freezeメソッドが使えるようになります。
```ruby
class Team
	extend DeepFreezable
	
	COUNTRIES = deep_freeze(['Japan', 'US', 'India'])
end

class Bank
	extend DeepFreezable
	
	CURRENCIES = deep_freeze({ 'Japan' => 'yen', 'US' => 'dollar', 'India' => 'rupee' })
end
```
 deep_freezeメソッドが呼び出されているのはクラス構文の直下です。なので、includeではなくextendでミックスインする必要がある。

#### テストコードを準備する
```ruby:test/deep_freezable_test.rb
require 'minitest/autorun'
require './lib/deep_freezable'

class DeepFreezableTest < Minitest::Test
	def test_deep_freeze
		#とりあえずモジュールが参照できることを確認する
		assert DeepFreezable
	end
end
```
```ruby:lib/deep_freezable.rb
module DeepFreezable
	def deep_freeze(array_or_hash)
		# 実装はあとで
	end
end
```

#### deep_freezeメソッドを実装する
ちゃんとしたテストコードから書き始める。まず、モジュールがミックスインされる先のクラスtesm.rbとbank.rbクラスを作成する
```ruby:lib/team.rb
require './lib/deep_freezable'

class Team
	extend DeepFreezable
	
	COUNTRIES = deep_freeze(['Japan', 'US', 'India'])
end
```
```ruby:lib/bank.rb
require './lib/deep_freezable'

class Bank
	extend DeepFreezable
	
	CURRENCIES = deep_freeze({ 'Japan' => 'yen', 'US' => 'dollar', 'India' => 'rupee' })
end
```
テストコードを修正
```ruby:test/deep_freeze_test.rb
require 'minitest/autorun'
require './lib/bank'
require './lib/team'

class DeepFreezableTest < Minitest::Test
	def test_deep_freeze_to_array
		# 配列の値は正しいか？
		assert_equal ['Japan', 'US', 'India'], Team::COUNTRIES
		# 配列自身がfreezeされているか？
		assert Team::COUNTRIES.frozen
		# 配列の要素すべてがfreezeされているか？
		assert Team::COUNTRIES.all? { |country| country.frozen? }
	end
end
```
まずテストを実行してみると当然ながら失敗します。
```bash
Run options: --seed 60062

# Running:

F

Finished in 0.001230s, 813.2064 runs/s, 813.2064 assertions/s.

  1) Failure:
DeepFreezableTest#test_deep_freeze [test/deep_freezable_test.rb:10]:
Expected: ["Japan", "US", "India"]
  Actual: nil

1 runs, 1 assertions, 1 failures, 0 errors, 0 skips
```
なので、deep_freezeメソッドを実装していきます。
```ruby:lib/deep_freezable.rb
module DeepFreezable
	def deep_freeze(array_or_hash)
		# 配列の各要素をfreeze
		array_or_hash.each do |element|
			element.freeze
		end
		# 配列自身をfreeze（かつ、これがメソッドの戻り値になる)
		array_or_hash.freeze
	end
end
```

#### deep_freezeメソッドをハッシュに対応させる
```ruby:test/deep_freeze_test.rb
require 'minitest/autorun'
require './lib/bank'
require './lib/team'

class DeepFreezableTest < Minitest::Test
	def test_deep_freeze
		# 配列の値は正しいか？
		assert_equal ['Japan', 'US', 'India'], Team::COUNTRIES
		# 配列自身がfreezeされているか？
		assert Team::COUNTRIES.freeze?
		# 配列の要素がすべてfreezeされているか？
		assert Team::COUNTRIES
	end
	
	def test_deep_freeze_to_hash
		# ハッシュの値は正しいか？
		assert_equal(
			{'Japan' => 'yen', 'US' => 'dollar', 'India' => 'rupee'},
			Bank::CURRENCIES
		)
		# ハッシュ自身がfreezeされているか？
		assert Bank::CURRENCIES.frozen
		# ハッシュの要素（キーと値）がすべてfreezeされているか？
		assert Bank::CURRENCIES.all? {|key, value| key.freeze? && value.freeze? }
	end
end
```
```ruby:lib/deep_freezable.rb
module DeepFreezable
	def deep_freeze(array_or_hash)
		case array_or_hash
		when Array
			array_or_hash.each do |element|
				element.freeze
			end
		when Hash
			array_or_hash.each do |key, value|
				key.freeze
				value.freeze
			end
		end
		array_or_hash.freeze
	end
end
```

### ミックスインについてもっと詳しく

#### includeされたモジュールの有無を確認する
特定クラスにincludeされているかは下記のメソッドで確認できる。
`クラス名.include?(モジュール名)`
`クラス名.include_modules`
モジュールの場合、includeのあとにdがつくので間違いやすい.
ancestorsメソッドならスーパークラスの情報も取得できる。
クラスのインスタンス作成後にも使いたい場合は
```ruby
ob = Object.new
ob.class.include?(モジュール名)
ob.class.included_modules
```
is_a?メソッドならclassメソッドをつけなくてもインスタンス.is_a?でinclude?と同じ確認ができる。

#### include先のメソッドを使うモジュール
Rubyは動的型付け言語である。以下のようにpriceというメソッドがinclude先に定義さｒていることを前提としたモジュール（値札を返す）定義されたクラスは全てpublicになります。
```ruby
module Taggable
	def price_tag
		# あえてselfをつけて呼び出してもいい(privateメソッドでなければ)
		# selfはinclude先のクラス(例えばProductクラス)のインスタンスになる
		# priceメソッドはinclude先で定義されているはず、という前提
		"#{price}円"
	end
end

class Product
	include Taggable
	
	def price
		1000
	end
end

product = Product.new
product.price_tag #=> "1000円"
```

#### Enumerableモジュール
 Enumerableモジュールは配列やハッシュ、範囲(Range)など、何かしらの繰り返し処理ができるクラスにincludeされているモジュール.
Enumerableモジュールには数多くのメソッドが定義されている。
```ruby
# 配列、ハッシュ、範囲でmapメソッドを使う
[1, 2, 3].map { |n| n * 10 }  #=> [10, 20, 30]
{ a: 1, b: 2, c: 3}.map { |k, v| [k, v * 10] }  #=> [[:a, 10], [:b, 20], [:c, 30]]
(1..3).map { |n| n * 10 }  #=> [10, 20, 30]

# 配列、ハッシュ、範囲でcountメソッドを使う
[1, 2, 3].count           #=> 3
{ a: 1, b: 2, c: 3}.count #=> 3
(1..3).count              #=> 3
```
Enumerableモジュールをincludeして、モジュールに定義されたメソッドを使えるようにする条件はたった一つだけ。

#### Comparableモジュールと<=>演算子
　Comparableモジュールは比較演算子を可能にする（つまり値の大小を識別できる）モジュール。
<=>演算子はその形状から「UFO演算子」と呼ばれている。
a <=> b が次のような結果を返す
- aがbより大きいなら正の整数
- aとbが等しいなら0
- aがbより小さいなら負の整数
- aとbが比較できない場合はnil
```ruby
2 <=> 1 #=> 1
2 <=> 2 #=> 0
1 <=> 2 #=> -1
2 <=> 'abc' #=> nil

'xyz' <=> 'abc' #=> 1
'abc' <=> 'abc' #=> 0
'abc' <=> 'xyz' #=> -1
'abc' <=> 123   #=> nil
```
 Comparableモジュールを独自のクラスにincludeして使うこともできる。たとえば、音楽のテンポを表すクラス。
```ruby
class Tempo
	include Comparable
	
	attr_reader :bpm
	
	# bpmはBeats Per Minuteの略で音楽の速さを表す単位
	def initialize(bpm)
		@bpm = bpm
	end
	
	# <=> はComparableモジュールで使われる演算子（メソッド）
	def <=>(other)
		# 同じTempoクラスであれば、bpm変数の比較結果を返す
		if other.is_a?(Tempo)
			# bpm同士を<=>で比較した結果を返す
			bpm <=> other.bpm
		else
			# 比較できない場合はnilを返す
			nil
		end
	end
	
	# irb上で結果を見やすくするためにinspectメソッドをオーバーライド
	def inspect
		"#{bpm}bpm"
	end
end

t_120 = Tempo.new(120)
t_180 = Tempo.new(180)

t_120 > t_180
t_120 <= t_180
t_120 == t_180
```
ちなみに、<=>演算子は並び替えを行う際にもよく利用される
```ruby
tempos = [Tempo.new(180), Tempo.new(60), Tempo.new(120)]
# sortメソッドの内部では並び替えの再に<=>演算子が使われる
tempos.sort
```

#### Kernelモジュール
　重要なモジュールKernelモジュール。
puts p print require loop　といったメソッドが用意されている。
全クラスの頂点にいるObjectクラスはKernelモジュールをincludeしている。

#### トップレベルはmainという名前のObject
次のようなファイルを作成したとき、クラス構文の外側は一体どういう扱いになるのか
```ruby
# ここはどこ？私は誰？

class User
	# Userクラスの定義
end
```
クラス構文やモジュール構文に囲まれていない一番外側の部分のことをトップレベルという。
```ruby
# ここはトップレベル
p self   #=> main
p self.class #=> Object

class User
	# ここはクラスの内部
	p self     #=> User
	p self.class #=> Class
end
```

#### モジュールとインスタンス変数
　モジュール内で定義したメソッドの中でインスタンス変数を読み書きすると、include先のクラスのインスタンス変数を読み書きしたことと同じになる。
```ruby
module NameChanger
	def change_name
		# include先のクラスのインスタンス変数を変更する
		@name = 'ありす'
	end
end

class User
	include NameChanger
	
	attr_reader :name
	
	def initialize(name)
		@name = name
	end
end

user = User.new('alice')
user.name #=> "alice"

# モジュールで定義したメソッドでインスタンス変数を書き換える
user.change_name
user.name  #=> "ありす"
```
 ただし、モジュールとmックス員先のクラスでインスタンス変数を共有するのはあまり良い設計ではない。なぜなら、インスタンス変数は未定義の状態でも自由に代入したり参照したりできるから。
 一方、メソッドであれば未定義のメソッドを呼び出したときにエラーが発生する。なので、特定のメソッドの存在を前提とするほうが安全。
```ruby
module NameChanger
	def change_name
		# セッターメソッド経由でデータを変更する
		self.name = 'ありす'
	end
end

class User
	include NameChanger
	
	# ゲッターメソッドとセッターメソッドを用意する
	attr_accessor :name
	de initialize(name)
		@name = name
	end
end

# Userクラスの使い方は先程と同じ
user = User.new('alice')
user.change_name
user.name

```

#### オブジェクトに直接ミックスインする
クラスだけでなくここのオブジェクトに特異メソッドとしてミックスインすることもできる。
```ruby
module Loggable
	def log(text)
		puts "[LOG] #{text}"
	end
end

s = 'abc'

# 文字列は通常logメソッドを持たない
s.log('Hello.')  # NoMethodError (undefined method `log' for "abc":String)

# 文字列sにLoggableモジュールのメソッドを特異メソッドとしてミックスインする
s.extend(Loggable) 

# Loggableモジュールのlogメソッドが呼び出せるようになる
s.log('Hello.')  #=> [LOG] Hello.
``` 

### モジュールを利用した名前空間の作成

#### 名前空間を分けて名前の衝突を防ぐ
 大規模なプログラムや外部に公開するライブラリを作ったりするときはクラス名の重複が問題になることがある。
```ruby
# 野球の2塁手という意味でSecondクラスを作成
class Second
	def initialize(player, uniform_number)
		@player = player
		@uniform_number = uniform_number
	end
end
```
```ruby
class Second
	def initialize(digits)
		@digits = digits
	end
end
```
2つのクラスを同時に使うときに区別するため、「名前空間（ネームスペース）」としてのモジュール。
同名のクラスがあっても外側のモジュール名さえ異なっていれば名前の衝突は発生しなくなる
```ruby
module Baseball
	# これはBaseballモジュールに属するSecondクラス
	class Second
		def initialize(player, uniform_number)
			@player = player
			@uniform_number = uniform_number
		end
	end
end

module Clock
	# これはClockモジュールに属するSecoundクラス
	class Second
		def initialize(digits)
			@digits = digits
		end
	end
end


# 二塁手のAliceを作成する
Baseball::Second.new('Alice', 13)
# 時計の13秒を作成する
Clock::Second.new(13)
```

### 関数や定数を提供するモジュールの作成

#### モジュールに特異メソッドを定義する
クラスにミックスインしなくてもモジュール単体でそのメソッドを呼び出したいというケースがある。そういう場合はモジュール実親に特異メソッドを定義すればいい。
```ruby
module Loggable
	# 特異メソッドとしてメソッドを定義する
	def self.log(text)
		puts "[LOG] #{text}"
	end
end

# 他のクラスにミックスインしなくてもモジュール単体でそのメソッドを呼び出せる
Loggable.log('Hello.')
```
　モジュールはクラスと違ってインスタンスが作れないため、newする必要がまったくない「単なるメソッド（関数）の集まり」を作りたいケースに向いている。
モジュールでもクラス同様にclass << selfを使えば、特異メソッドが定義できる。特異メソッドをたくさん定義するにはいい。
```ruby
module Loggable
	class << self
		def log(text)
			puts "[LOG] #{text}"
		end
		
		# 以下、ほかの特異メソッドを定義
	end
end

Loggable.log('Hello.')  #=> 
```

#### module_functionメソッド
　ミックスインとしもて使えて、なおかつモジュールの特異メソッドとしても使える、一石二鳥なメソッドを定義できる.
```ruby
module Loggable
	def log(text)
		puts "[LOG] #{text}"
	end
	# logメソッドをミックスインとしても、モジュールの特異メソッドとしても使えるようにする
	# (module_functionは対象メソッドの定義よりも下で呼び出すこと
	module_function :log
end

# モジュールの特異メソッドとしてlogメソッドを呼び出す
Loggable.log('Hello')

# Loggableモジュールをincludeしたクラスを定義する
class Product
	include Loggable
	
	def title
		# includeしたLoggableモジュールのlogメソッドを呼び出す
		log 'title is called.'
		'A great movie'
	end
end

# ミックスインとしてlogメソッドを呼び出す
product = Product.new
product.title
```
このように、ミックスインとモジュールの特異メソッドの両方で使えるメソッドのことをモジュール関数と呼ぶ
ちなみに、module_functionでモジュール関数にして、ミックスインすると自動的にprivateメソッドになる。
```ruby
product = Product.new
product.log 'Hello'  #=> NoMethodError (private method `log' called for #<Product:0x000000000519afc8>)
```
また、module_funcitonメソッドを引数なしで呼び出した場合は、そこから下に定義されたメソッドがすべてモジュール関数になる。


#### モジュールに定数を定義する
モジュールにも定数を定義することができる。
```ruby
module Loggable
	# 定数を定義する
	PREFIX = '[LOG]'.freeze
	
	def log(text)
		puts "#{PREFIX) #{text}"
	end
end

# 定数を参照する
Loggable::PREFIX
```

#### モジュール関数や定数を持つモジュールの例
モジュール関数や定数を持つ、代表的なRubyの組み込みライブラリはMathモジュールです。
```ruby
# モジュールの特異メソッドとしてsqrt（平方根）メソッドを利用する
Math.sqrt(2)

class Calculator
	include Math
	
	def calc_sqrt(n)
		# ミックスインとしてMathモジュールのsqrtメソッドを使う
		sqrt(n)
	end
end

calculator = Calculator.new
calculator.calc_sqrt(2)
```

### 状態を保持するモジュールの作成
　クラスインスタンス変数を使って、クラス自身にデータを保持できます。モジュールでも使える。外部ライブラリ（gem）では、そのライブラリを実行するための設定値（config値）をモジュール自身に保持させることがある。
```ruby
# AwesomeApiは何らかのWeb APIを利用するライブラリ、という想定
module AwesomeApi
	# 設定値を保持するクラスインスタンス変数を用意する
	@base_url = ''
	@debug_mode = false
	
	# クラスインスタンス変数を読み書きするための特異メソッドを定義する
	class << self
		def base_url=(value)
			@base_url = value
		end
		
		def base_url
			@base_url
		end
		
		def debug_mode=(value)
			@debug_mode = value
		end
		
		def debug_mode
			@debug_mode
		end
		
		# 上ではわかりやすくするために明示的にメソッドを定義したが、本来は以下の1行で済む
		# attr_accessor :base_url, :debug_mode
	end
end

# 設定値を保存する
AwesomeApi.base_url = 'http://example.com'
AwesomeApi.debug_mode = true

# 設定値を参照する
AwesomeApi.base_url  #=> "http://example.com"
AwesomeApi.debug_mode #=> true
```
　モジュールじゃなくクラスを使って実現できる。ただし、モジュールはインスタンス化できない点がクラスと異なる。インスタンスを作る必要がないのなら、モジュールにしておいたほうがほかの開発者に変な勘違いをさせる心配がない。
このコードはデザインパターン本来のシングルトンパターンには合致しないが、事実上AwesomeApiというモジュールを「唯一、１つだけ」のオブジェクトと見なしてデータを保持させている。


#### Column　Singletonモジュールを使う
Singletonモジュールをincludeすると、クラスの挙動が次のようになる
- newメソッドがprivateになり、外部から呼び出せなくなる
- クラスの特異メソッドとしてinstanceメソッドが定義され、ここから「唯一、１つだけ」のインスタンスを取得できる。
```ruby
require 'singleton'

class Configuration
	# Singletonモジュールをincludeする
	include Singleton
	
	attr_accessor :base_url, :debug_mode
	
	def initialize
		# 設定値を初期化する
		@base_url = ''
		@debug_mode = false
	end
end

# Configrationクラスはnewできない
config = Configration.new
#=> NoMethodError (private method `new' called for Configuration:Class)
	
# instanceメソッドを使ってインスタンスを取得する
config = Configuration.instance
# 設定値を設定する
config.base_url = 'http://example.com'
config.debug_mode = true

# instanceメソッドを使って再度インスタンスを取得する
other = Configuration.instance
# 先程設定した設定値を取得できる
other.base_url    #=> "http://example.com"
other.debug_mode  #=> true

# どちらも全く同じオブジェクト（インスタンス）になっている
config.object_id  #=> 42855460
other.object_id   #=> 42855460
config.equal?(other) #=> true
```
#### Column モジュールの用途は一つとは限らない
```ruby
# AwesomeApiモジュールは設定値を保持する（用途その１）
module AwesomeApi
	@base_url = ''
	@debug_mode = false
	
	class << self
		attr_accessor :base_url, :debug_mode
	end
end

# こちらではAwesomeApiモジュールが名前空間として使われる（用途その２）
module AwesomeApi
	class Engine
		# クラスの定義
	end
end
```

### モジュールに関する高度な話題

#### メソッド探索のルールを理解する
to_sメソッドをモジュールに定義し、スーパークラスに定義し、自分自身に定義し、どの順番で呼び出されるのか。
- 自分自身のto_sメソッド
- 2番めにincludeしたモジュールのto_sメソッド
- 1番めにincludeしたモジュールのto_sメソッド
- スーパークラスであるto_sメソッド
- その大元であるObjectクラスのto_sメソッド
特に暗記する必要はなく、Classオブジェクトに対してancestorsメソッドを呼び出せば、クラスやモジュールがどの順番でメソッド探索されうか確認することができる。


#### prependでモジュールをミックスインする
　モジュールをミックスインして使うにはincludeが一般的だが、prependでミックスインすることもできる。
 prependの特徴は同名のメソッドがあったとき、ミックスインしたクラスよりも先にモジュールのメソッドが呼ばれるところ。
```ruby
module A
	def to_s
		"<A> #{super}"
	end
end

class Product
	# includeではなくprependを使う
	prepend A
	
	def to_s
		"<Product> #{super}"
	end
end

product = Product.new
product.to_s  #=> "<A> <Product> #<Product:0x0000000005153240>"
# includeだと結果は "<Product> <A> #<Product:0x000000000511c330>"
```

#### prependで既存メソッドを置き換える
prependを活用できる場面のひとつが、オリジナルの実装を生かした既存メソッドの置き換え。
prependがなかったころは以下のようにエイリアスメソッドを使って実現していた。
```ruby
# 以下のProductクラスは外部ライブラリで定義されている想定
class Product
	def name
		"A great film"
	end
end

# 変更前のnameメソッドの実行結果
product = Product.new
product.name  #=> "A great film"

# 既存メソッドを変更するためにProductクラスを再オープンする
class Product
	# 既存のnameメソッドはname_originalという名前で呼出せるようにしておく
	alias name_original name
	
	# nameメソッドの挙動を変える
	# (もともと実装されていたnameメソッドも再利用する)
	def name
		"<<#{name_original}>>"
	end
end

# 変更後のnameメソッドの実行結果  (ついでに、エイリアスメソッドの実行結果)
product.name  #=> "<<A great film>>"
product.name_original #=> "A great film"
```
以下はprependでの実装
```ruby
class Product
	def name
		"A great film"
	end
end

# prependするためのモジュールを定義
module NameDecorator
	def name
		# prependするとsuperはミックスインした先のクラスのnameメソッドを呼び出す
		"<<#{super}>>"
	end
end

# 既存メソッドを変更するためにProdcutクラスを再オープンする
class Product
	# includeではなくprepndでミックスインする
	prepend NameDecorator
end

# エイリアスメソッドを使った場合と同じ結果が得られる
product = Product.new
product.name  #=> "<<A great film>>"
```
ほかのクラスに対しても簡単に同じ変更を適用できる
```ruby
# Prodcutクラスと同じようにnameメソッドを持つクラスがあったとする
class User
	# prependを使えばUserクラスのnameメソッドも置き換えることができる
	prepend NameDecorator
	
	def name
		'Alice'
	end
end

user = User.new
user.name  #=> "<<Alice>>"
```

#### 有効範囲を現地絵できるrefinements
　標準や外部ライブラリを後からオーバーライドしたり、独自メソッドを追加できる。とはいえ、広範囲に使われるクラスを独自に変更すると思わぬ不具合に遭遇するリスクも高くなる。
そのリスク軽減がrefinementsという有効範囲（スコープ）を限定する機能がある。
```ruby
module StringShuffle
	# refinementsが目的なので、refineメソッドを使う
	refine String do
		def shuffle
			chars.shuffle.join
		end
	end
end
```
refinementsを有効にするためにはusingというメソッドを使う。以下のようにすることで、Userクラスの内部においてのみ、shuffleメソッドが有効になる.
```ruby
# 通常はStringクラスにshuffleメソッドは無い
'Alice'.shuffle  #=> NoMethodError (undefined method `shuffle' for "Alice":String)

class User
	# refinementsを有効にする
	using StringShuffle
	
	def initialize(name)
		@name = name
	end
	
	def shuffled_name
		# Userクラスの内部であればStringクラスのshuffleメソッドが有効になる
		@name.shuffle
	end
	
	# Userクラスをぬけるとrefinementsは無効になる
end

user = User.new('Alice')
# Userクラス無いではshuffleメソッドが有効になっている
user.shuffled_name  #=> "elAic"

# Userクラスを経由しない場合はshuffleメソッドは使えない
'Alice'.shuffle  #=> NoMethodError (undefined method `shuffle' for "Alice":String)
	
```


#### Column 二重コロン(::)とドット（。）の違い
定数を参照したりするときは二重コロンを使い、メソッドを呼び出すときはドットを使うのが典型的な使い方
```ruby
module Sample
	class User
		NAME = 'Alice'.freeze
		
		def self.hello(name = NAME)
			"Hello, I am #{name}."
		end
	end
end

Sample::User::NAME  #=> "Alice"
Sample::User.hello  #=> "Hello, I am Alice."
# メソッドにかんしては　二重コロンを使うこともできる
Sample::User::hello #=> "Hello, I am Alice."
```

## 第9章　例外処理を理解する

### 例外の補足

#### 発生した例外を補足しない場合
```ruby
module Greeter
	def hello
		'hello'
	end
end
greeter = Greeter.new
```
モジュールはインスタンスをつくることができないので、例外（エラー）が発生する。

#### 例外を補足して処理を続行する場合
以下のように書くことでプログラムを続行させる。
```ruby
begin
	# 例外が起きうる処理
rescue
	# 例外が発生した場合の処理
end
```
```ruby
puts 'Start.'
module Greeter
	def hello
		'hello'
	end
end

# 例外処理を組み込んで例外に対処する
begin
	greeter = Greeter.new
rescue
	puts '例外が発生したが、このまま続行する'
end

# 例外処理を組み込んだので、最後まで実行可能
puts 'End.'
```
これはサンプルで好ましくない例外処理

#### 例外処理の流れ
```ruby
# method_1にだけ例外処理を記述する
def method_1
	puts 'method_1 start.'
	begin
		method_2
	rescue
		puts '例外処理が発生しました'
	end
	puts 'method_1 end.'
end

def method_2
	puts 'method_2 start.'
	method_3
	puts 'method_2 end.'
end

def method_3
	puts 'method_3 start.Err'
	# ZeroDivisionErrorを発生させる
	1 / 0
	puts 'method_3 end.Err'
end

# 処理を開始する
method_1
#=> method_1 start.
#   method_2 start.
#   method_3 start.Err
#   例外処理が発生しました
#   method_1 end.
#   => nil
```
begin ～　rescue ～　end　があればmethod_1だけ処理を続行している。なければ、例外発生時にmethod_1の処理も中断される。

#### 例外オブジェクトから情報を取得する
```ruby
begin
	1 / 0
rescue => e
	puts "エラークラス： #{e.class}"
	puts "エラーメッセージ： #{e.message}"
	puts "バックトレース -----"
	puts e.backtrace
	puts "-----"
end
#=> エラークラス： ZeroDivisionError
#   エラーメッセージ： divided by 0
#   バックトレース -----
#   (irb):33:in `/'
#   (irb):33:in `irb_binding'
```

#### クラスを指定して補足する例外を限定する
```ruby
begin
	1 / 0
rescue ZeroDivisionError
	puts "0で除算しました"
end
#=> 0で除算しました
```
```ruby
begin
	'abc'.foo
rescue ZeroDivisionError
	puts "0で除算しました"
rescue NoMethodError
	puts "存在しないメソッドが呼び出されました"
end
```
```ruby
begin
	'abc'.foo
rescue ZeroDivisionError, NoMethodError => e
	puts "0で除算したか、存在しないメソッドが呼び出されました"
	puts "エラー： #{e.class} #{e.message}"
end
#=> 0で除算したか、存在しないメソッドが呼び出されました
#   エラー： NoMethodError undefined method `foo' for "abc":String
```

#### 例外クラスの継承関係を理解する
すべての例外クラスはExceptionクラスを継承している。StandardErrorクラスは通常のプログラムで発生する可能性の高い例外を表すクラス。
NoMemoryErrorクラスやSystemExitクラスはStandardErrorクラスを継承していない。いわば通常のプログラムでは発生しない特殊エラー
以下のようにExceptionクラスを指定すると、StandardErrorとは無関係のエラーまで補足することになりよろしくない
```ruby
#例外処理の悪い例
begin
	# 処理
rescue Exception
	# Exceptionとそのいサブクラスが補足される。つまりNoMemoryErrorクラスやSystemExitまで補足される
end
```

#### 継承関係とrescue節の順番に注意する
recue節に例外クラスを指定すると、そのクラス自身とそのサブクラスが補足の対象になる。
例外クラスの継承関係とrescue節を書く順番に注意永遠に実行されないrescue節を作ることになる。
NameErrorとNoMethodErrorの継承関係

   Exception
　　　　　　↑
  StandardError
  　　　　 ↑
    NameError
	    ↑
  NoMethodError
  
以下の2つ目のrescue節は永遠に実行されない
```ruby
# 間違った例外処理の例
begin
	# NoMethodErrorを発生させる
	'abc'.foo
rescue NameError
	# NoMethodErrorはここで補足される
	puts 'NameErrorです'
rescue NoMethodError
	# このrescue節は永遠に実行されない
	puts 'NoMethodErrorです'
end
#=> NameErrorです。
```

#### 例外発生時にもう一度処理をやりなおすretry
ネットワークエラーのように一時的に発生している問題が例外の原因であれば、何度かやりなおすことで正常に実行できる可能性がある。
ただし、無条件にretryし続けると、例外が解決しない場合に無限ループを作ってしまう恐れがある.
その場合はカウンタ変数を用意してretryの回数を制限するのがいい。
```ruby
retry_count = 0
begin
	puts '処理を開始します、'
	# わざと例外を発生させる
	1 / 0
rescue
	retry_count += 1
	if retry_count <= 3
		puts "retryします。 (#{retry_count}回目)"
		retry
	else
		puts 'retryに失敗しました'
	end
end
```

### 意図的に例外を発生させる
例外を補足ではなく発生させる場合はraiseメソッドを使う
```ruby
def currency_of(country)
	case country
	when :japan
		'yen'
	when :us
		'dollar'
	when :india
		'rupee'
	else
		# 意図的に例外を発生させる
		raise "無効な国名です。 #{country}"
	end
end

currency_of(:japan)  #=> "yen"
currency_of(:italy)  #=> RuntimeError (無効な国名です。 italy)
```
raiseメソッドに文字列だけを渡したときはRuntimeErrorクラス例外が発生する。
特定クラスを指定することができる。
```ruby
# raise ArgmentError, "無効な国名です #{country}"
#　例外クラスのインスタンスを渡す(newの引数はエラーメッセージになる)
raise ArgumentError.new("無効な国名です。 #{country}"
```

#### 安易にrescueを使わない
RailsのようなWebアプリケーションフレームワークでは、例外発生時の共通処理が最初から組み込まれている。
なので、自分でrescueせずとも、フレームワークに例外処理を委ねたほうがいい。
「例外が発生したらs区座に異常終了させよう」もしくは「フレームワークの共通処理に全部丸投げしよう」と考えるほうが安全。

#### rescueしたら情報を残す
例外が発生してもrescueしない、というのが例外処理の原則。だが、rescueすべきケースも存在する。
100人のメール送信で1人エラーで全員に送れないという場合は例外をrescueして、最後のユーザまでメール送信を続行する、と考えたほうが合理的。
ただし、最低でも発生した例外のクラス名、エラーメッセージ、バックトレースの3つはログやターミナルに出力する。
```ruby
# 大量のユーザにメールを送信する(例外が起きても最後まで続行する)
users.each do |user|
	begin
		# メール送信を続行する
		send_mail_to(user)
	rescue => e
		# 例外のクラス名、エラーメッセージ、バックトレースをターミナルに出力
		# (ログファイルがあればそこに出力するほうがベター)
		puts "#{e.class}: #{e.message}"
		puts e.backtrace
	end
end
```

#### 例外処理の対象範囲と対象クラスを極力絞り込む
例外処理の範囲が広すぎたり、補足する例外クラスの種類が多すぎたりすると、本来は異常終了扱いにすべき例外まで続行可能な例外として扱われる恐れがある。
```ruby
require 'date'

# 平成の日付文字列をDateオブジェクトに変換する
def convert_heisei_to_date(heisei_text)
	begin
		m = heisei_text.match(/平成(?<jp_year>\d+)年(?<month>\d+)月(?<day>\d+)日/)
		year = m[:jp_year].to_i + 1988
		month = m[:month].to_i
		day = m[:day].to_i
		Date.new(year, month, day)
	rescue
		# 例外が起きたら（＝無効な日付が渡されたら）nilを返したい。
		nil
	end
end
```
メソッドの実行中に発生した例外すべて飲みこんでnilを返す。しかし、実際は不正な日付を渡されて例外が発生するのはDate.new(year,month,day)の部分だけ。
そのときに発生する例外クラスはArgmentErrorクラス。なので、以下の書き方が望ましい。
```ruby
def convert_heisei_to_date(heisei_text)
	m = heisei_text.match(/平成(?<jp_year>\d+)年(?<month>\d+)月(?<day>\d+)日/)
	year = m[:jp_year].to_i + 1988
	month = m[:month].to_i
	day = m[:day].to_i
	# 例外処理の範囲を狭め、補足する例外クラスを限定する
	begin
		Date.new(year, month, day)
	rescue ArgmnetError
		# 無効な日付であればnilを返す
		nil
	end
end

convert_heisei_to_date('平成28年12月31日')  #=> #<Date: 2016-12-31 ((2457754j,0s,0n),+0s,2299161j)>
convert_heisei_to_date('平成28年99月99日')  #=> nil
```

#### 例外処理よりも条件分岐を使う
例外の発生がある程度予想できる処理であれば、実際に実行する前に問題の有無を確認できる場合がある。
Dateオブジェクトなら、Date.valid_date?というメソッドで正しい日付かどうかを確認することができる。
```ruby
require 'date'

def convert_heisei_to_date(heisei_text)
	m = heisei_text.match(/平成(?<jp_year>\d+)年(?<month>\d+)月(?<day>\d+)日/)
	year = m[:jp_year].to_i + 1988
	month = m[:month].to_i 
	day = m[:day].to_i 
	# 正しい日付の場合のみ、Dateオブジェクトを作成する
	if Date.valid_date?(year, month, day)
		Date.new(year, month, day)
	end
end
convert_heisei_to_date('平成28年12月31日')  #=> #<Date: 2016-12-31 ((2457754j,0s,0n),+0s,2299161j)>
convert_heisei_to_date('平成28年99月99日')  #=> nil
```
begin～rescueを使うよりも条件分岐を使ったほうが可読性やパフォーマンス面で有利。
例外処理を書く前にAPIドキュメントを読み、問題の有無を事前に確認できるメソッドが用意されていないかチェックする。

#### 予期しない条件は異常終了させる
case分で条件分岐を作る場合、when節で想定可能なパターンをすべて網羅し、else節では「想定外のパターン」として例外を発生させることを検討する。
```ruby
# elseに入ったら例外を発生させるパターン（良い例）
def currency_of(country)
	case country
	when :japan
		'yen'
	when :us
		'dollar'
	when :india
		'rupee'
	else
		raise ArgumentError, "無効な国名です。 #{country}"
	end
end
# 例外が発生する
currency_of(:italy)  #=> ArgumentError (無効な国名です。 italy)
```

### 例題：正規表現チェッカープログラムの作成
```ruby:regexp_checker.rb
print 'Text?: '
# 入力文字の改行コードを削除
text = gets.chomp

# 例外処理を組み込んで再入力可能にする
begin
	print 'Pattern?: '
	pattern = gets.chomp
	regexp = Regexp.new(pattern)
rescue RegexpError => e
	puts = Invalid pattern: #{e.message}"
	retry
end

matches = text.scan(regexp)
if matches.size > 0
	puts "Matched: #{matches.join(', ')}"
else
	puts "Nothing matched."
end
```

### 例外処理についてもっと詳しく
#### ensure
　例外が発生してもしなくても必ず実行したい処理がでてくる。DB接続の切断など。
そんな場合ensure節を加えることで必ず実行される.
```ruby
# 書き込みモードでファイルを開く
file = File.open('some.txt', 'w')

begin
	# ファイルに文字列を書き込む
	file << 'Hello'
ensure
	# 例外の有無に関わらず必ずファイルをクローズする
	file.close
end	
```

#### ensureの代わりにブロックを使う
```ruby
# ブロック月でオープンすると、メソッドの実行後に自動的にクローズされる
File.open('some.txt', 'w') do |file|
	file << 'Hello'
end
```
```ruby
File.open('some.txt', 'w') do |file|
	file << 'Hello'
	# わざと例外を発生させる
	1 / 0
end
# 例外は発生するものの、openメソッドによってクローズ処理自体は必ず行われる。
```

#### 例外処理と戻り値
```ruby
def some_method(n)
	begin
		1 / n
		'OK'
	rescue
		'error'
	ensure
		'ensure'
	end
end

some_method(1) #=> "OK"
some_method(0) #=> "error"
```
**Column ensure節ではreturnを使わない**  
ensure節にreturnを書くと正常時も例外発生時もensureの値がメソッドの戻り値になる。

#### begin/endを省略するrescue修飾子
rescueは修飾子として使うこともできる。
`例外が発生しそうな処理　rescue　例外が発生したときの戻り値`
```ruby
# 例外が発生しない場合
1 / 1 rescue '例外発生'  #=> 1

# 例外が発生する場合
1 / 0 rescue '例外発生'  #=> "例外発生"
```
```ruby
require 'date'

def to_date(string)
	begin
		# 文字列のバースを試みる
		Date.parse(string)
	rescue ArgmentError
		# バースできに場合はnilを返す
		nil
	end
end
```
上記のコードをrescue修飾子を使って書き換える
```ruby
require 'date'

def to_date(string)
	Date.parse(string) rescue nil
end

to_date('2017-01-01')  #=> #<Date: 2017-01-01 ((2457755j,0s,0n),+0s,2299161j)>
to_date('abc-defg')	   #=> nil
```
ただし、補足する例外クラスを指定することはできない。rescue修飾子を使うとStandardErrorとそのサブクラスが補足される。
細かい制御するならrescue修飾子ではなく、begin～endを使ったほうがいい。

#### $!と$@に格納される例外情報
Rubyでは最後に発生した例外は組み込み変数の$!に格納される。また、バックトレース情報は$@に格納される。また、バックトレース情報は$@に
```ruby
# rescue節で例外情報を変数eに格納する
begin
	1 / 0
rescue => e
	puts "#{e.class}, #{e.message}"
	puts e.backtrace
end

# 組み込み変数の$!と$@に格納された例外情報を使う
begin
	1 / 0
rescue
	puts "#{$!.class} #{$!.message}"
	puts $@
end
```

#### 例外処理のbegin/endを省略できるケース
メソッドの中身全体が例外処理で囲まれている場合はbeginとendキーワードを省略できる。
```ruby
def fizz_buzz(n)
	begin
		if n % 15 == 0
			'Fizz Buzz'
		elsif n % 3 == 0
			'Fizz'
		elsif n % 5 == 0
			'Buzz'
		else
			n.to_s
		end
	rescue => e
		puts "#{e.class} #{e.message}"
	end
end
```
このように省略して書ける
```ruby
def fizz_buzz(n)
	if n % 15 == 0
		'Fizz Buzz'
	elsif n % 3 == 0
		'Fizz'
	elsif n % 5 == 0
		'Buzz'
	else
		n.to_s
	end
rescue => e
	puts "#{e.class}, #{e.message}"
end

fizz_buzz(nil)  #NoMethodError, undefined method `%' for nil:NilClass
```

**Column 二重に例外を発生させないようにしよう**  
rescue節で誤りがあると、別の例外が発生して異常終了する場合がある。
ちなみに、rescue節やensure節で例外が発生した場合は、Exceptionクラスのcauseメソッドでもともと発生していた例外情報を取得できる
```ruby
def some_method
	1 / 0
end

begin
	some_method
rescue => e
	puts "エラーが発生しました： #{e.class} #{e.message}"
	puts e.backtrace
	# 元の例外を取得する(存在しなければnilが返る)
	original = e.cause
	unless original.nil?
		puts "元の例外： #{original.class} #{original.message}"
		puts original.backtrace
	end
end
```

#### rescueした例外を再度発生させる
rescue節の中でraiseメソッドを使うこともできる。このときraiseメソッドの引数を省略すると、rescue節で補足した例外をもう一度発生させることができる。
情報はログにのこしたりメールで送信したりしたいというときに、このテクニックが使える。
```ruby
def fizz_buzz(n)
	if n % 15 = 0
		'Fizz Buzz'
	elsif n % 3 == 0
		'Fizz'
	elsif n % 5 == 0
		'Buzz'
	else
		n.to_s
	end
rescue => e
	# 発生した例外やログをメールに残す（ここはputsで代用）
	puts "[LOG] エラーが発生しました： #{e.class} #{e.message}"
	# 補足した例外を再度発生させ、プログラム自体は異常終了させる
	raise
end

fizz_buzz(nil)
```

#### 独自の例外クラスを定義する
```ruby
class NoCountryError < StandardError
	# 国名を属性として取得できるようにする
	attr_reader :country
	
	def initialize(message, country)
		@country = country
		super("#{message} #{country}")
	end
end

def currency_of(country)
	case country
	when :japan
		'yen'
	when :us
		'dollar'
	when :india
		'rupee'
	else
		# 独自に定義したNoCountryErrorを発生させる
		raise NoCountryError.new("無効な国名です" , country)
	end
end

begin 
	currency_of(:italy)
rescue NoCountryError => e
	# エラーメッセージと国名を出力する
	puts e.message
	puts e.country
end
```


## 第10章 yieldとProcを理解する
 ブロックを利用するメソッドを自分で定義すると、ブロックそのものを引数として受け取ったり、別のメソッドに引数として渡したりすることもできる。

#### この章の例題：ワードシンセサイザー
この本の学習のために作成したプログラミング問題。
**■エフェクトの種類**  
- リバース
- エコー
- ラウド

**■WordSynthの実装コード**  
まずは脇役のWordSynthクラスの実装
```ruby
class WordSynth
	def initialize
		@effects = []
	end

	def add_effect(effect)
		@effects << effect
	end

	def play(original_words)
		@effects.inject(original_words) do |word, effect|
			# 効果を適用する（エフェクトメソッドを呼び出す）Rubyだとメッセージを送るになるのかな。
			effect.call(words)
		end
	end
end
```

### ブロックを利用するメソッドの定義とyield

#### yieldを使ってブロックの処理を呼び出す
```ruby
def greeting
	puts 'おはよう'
	puts 'こんばんは'
end
#=> おはよう
#   こんばんは
```
ブロック付きで呼び出すと結果が変わらない。
```ruby
greeting do
	puts 'こんにちは'
end
#=> おはよう
#   こんばんは
```
そこで、メソッドにyieldを使えばブロックの処理も実行される。
```ruby
def greeting
	puts 'おはよう'
	# ここでブロックの処理を呼び出す
	yield
	puts 'こんばんは'
end

greeting do
	puts 'こんにちは'
end
#=> おはよう
#   こんにちは
#   こんばんは
```
yieldを複数回書けば、ブロックも複数回呼ばれる。
ブロック無しでメソッドが呼ばれると、エラーが発生する。
```ruby
# わざとブロックを付けずに呼び出すとエラー
greeting
#=> おはよう
#   LocalJumpError (no block given (yield))
```
なので、block_given?メソッドを使ってエラーを回避する。
```ruby
def greeting
	puts 'おはよう'
	# ブロックの有無を確認してからyieldを呼び出す
	if block_given?
		yield
	end
	puts 'こんばんは'
end

greeting
```
yieldはブロックに引数を渡したり、ブロックの戻り値を受け取ったりできる。
```ruby
def greeting
	puts 'おはよう'
	# ブロックに引数をわたし、戻り値を受け取る
	text = yield 'こんにちは'
	# ブロックの戻り値をコンソールに出力する
	puts text
	puts 'こんばんは'
end

greeting do |text|
	# yieldで渡された文字列（"こんにちは"）を2回繰り返す
	text * 2
end
#=> おはよう
#   こんにちはこんにちは
#   こんばんは
```
yieldとブロックでやりとりする引数は個数の過不足に寛容。
```ruby
def greeting
	puts 'おはよう'
	# 2この引数をブロックにわたす
	text = yield 'こんにちは', 12345
	puts text
	puts 'こんばんは'
end

greeting do |text|
	# ブロック引数が1つであれば、2つ目の引数は無視される
	text * 2
end
#=>おはよう
#  こんにちはこんにちは
#  こんばんは

def greeting
	puts 'おはよう'
	# 1この引数をブロックにわたす
	text = yield 'こんにちは'
	puts text
	puts 'こんばんは'
end

greeting do |text, other|
	# ブロック引数が２つであれば、2つ目の引数はnilになる
	text * 2 + other.inspect
end
#=> おはよう
#   こんにちはこんにちはnil
#   こんばんは
```

#### ブロックを引数として明示的に受け取る
以下はyieldではなく、メソッドのメソッドの引数として受け取ったブロックをcallメソッドで実行するコード例
```ruby
# ブロックをメソッドの引数として受け取る（blockの引数名は自由に付けられる）
def greeting(&block)
	puts 'おはよう'
	# callメソッドを使ってブロックを実行する
	text = block.call('こんにちは')
	puts text
	puts 'こんばんは'
end

greeting do |text|
	text * 2
end
```
引数の名前は自由だが、ブロックの引数はメソッド定義につき1つしか指定できない。
また、他の引数がある場合、ブロック引数は必ず最後に指定する必要がある。
```ruby
def greeting(&block)
	puts 'おはよう'
	# ブロックが渡されていなければblockはnil
	unless block.nil?
		text = block.call('こんにちは')
		puts text
	end
	puts 'こんばんは'
end

# ブロックなしで呼び出す
greeting

# ブロック付きで呼び出す。
greeting do |text|
	text * 2
end
```
ちなみにブロックを引数として受け取る場合でもyieldやblock_givenメソッドは使用可能
```ruby
def greeting(&block)
	puts 'おはよう'
	# 引数のblockを使わずにblock_givenやyieldを使っても良い
	if block_given?
		text = yield 'こんにちは'
		puts text
	end
	puts 'こんばんは'
end
```
ブロックを引数にするメリットの1つは、ブロックを他のメソッドに引き渡せるようになること。
```ruby
# 日本語版のgreetingメソッド
def greeting_ja(&block)
	texts = ['おはよう', 'こんにちは', 'こんばんは']
	# ブロックを別のメソッドに引き渡す
	greeting_common(texts, &block)
end

# 英語版のgreetingメソッド
def greeting_en(&block)
	texts = ['good morning', 'hello', 'good evening']
	# ブロックを別のメソッドに引き渡す
	greeting_common(texts, &block)
end

# 出力処理用の共通メソッド
def greeting_common(texts, &block)
	puts texts[0]
	# ブロックを実行する
	puts block.call(texts[1])
	puts texts[2]
end

# 日本語版のgreetingメソッドを呼び出す
greeting_ja do |text|
	text * 2
end

# 英語版のgreetingメソッドを呼び出す
greeting_en do |text|
	text * 2
end
```
```ruby
def greeting(&block)
	puts 'おはよう'
	text =
		if block.arity == 1
			# ブロック引数が1個の場合
			yield 'こんにちは'
		elsif block.arity == 2
			# ブロック引数が2この場合
			yield 'こんに', 'ちは'
		end
	puts text
	puts 'こんばんは'
end

# 1このブロック引数でメソッドを呼び出す
greeting do |text|
	text * 2
end

# 2このブロック引数でメソッドを呼び出す
greeting do |text1 , text2|
	text1 * 2 + text2 * 2
end
```

### Procオブジェクト

#### Procオブジェクトの基礎
 Procクラスはブロックをオブジェクト化するためのクラスです。例えば、Stringクラスであれば文字列を、Integerクラスは整数を表す。Procクラスはブロック、つまり「何らかの処理（何らかの手続）」を表す。
 ```ruby
# Helloという文字列を返すProcオブジェクトを作成する
hello_proc = Proc.new do
	'Hello'
end

# do ... end のかわりに{}を使っても良い
hello_proc = Proc.new { 'Hello' }
```
Procオブジェクトを実行したい場合はcallメソッドを使う。
```ruby
# Helloという文字列を返すProcオブジェクトを作成する
hello_proc = Proc.new { 'Hello!' }
# Procオブジェクトを実行する
hello_proc.call
```
実行時に引数を利用するProcオブジェクトも定義できる。
```ruby
add_proc = Proc.new { |a, b| a + b }
add_proc.call(10, 20)
# デフォルト値も指定できる。
add_proc = Proc.new { |a = 0, b = 0| a + b }
add_proc.call
add_proc.call(10)
add_proc.call(10, 20)
```

#### Procオブジェクトをブロックの代わりに渡す
Procオブジェクトはブロックと同じように「処理のかたまり」を表すが、ブロックとは異なり、オブジェクトとして扱うことができる。つまり、変数に入れて別のメソッドに渡したり、Procオブジェクトに対してメソッドを呼び出したりすることができる。
```ruby
def greeting(&block)
	puts 'おはよう'
	text = block.call('こんにちは')
	puts text
	puts 'こんばんは'
end
```
前の節では「引数のblockはメソッド実行時に紐付けられたブロックである」と説明しました。その説明にもう一言付け加えるなら、「引数のblockはProcオブジェクトである」と言うこともできる。
```ruby
def greeting(&block)
	# blockのクラス名を表示する
	puts block.class
	
	puts 'おはよう'
	text = block.call('こんにちは')
	puts text
	puts 'こんばんは'
end

greeting do |text|
	text * 2
end
```
arityメソッドはProcクラスのインスタンスメソッド。
```ruby
def greeting(&block)
	puts 'おはよう'
	text = block.call('こんにちは')
	puts text
	puts 'こんばんは'
end

# Procオブジェクトを作成し、それをブロックの代わりとしてgreetingメソッドにわたす
repeat_proc = Proc.new { |text| text * 2 }
greeting(&repeat_proc)
```

#### Procオブジェクトを普通の引数として渡す
```ruby
# ブロックではなく、1このProcオブジェクトを引数として受け取る(&を付けない)
def greeting(arrange_proc)
	puts 'おはよう'
	text = arrange_proc.call('こんにちは')
	puts text
	puts 'こんばんは'
end

# Procオブジェクトを普通の引数としてgreetingメソッドにわたす(&を付けない)
repeat_proc = Proc.new { |text| text * 2 }
greeting(repeat_proc)
```
```ruby
# 3種類のProcオブジェクトを受け取り、それぞれの挨拶文字列に適用するgreetingメソッド
def greeting(proc_1, proc_2, proc_3)
	puts proc_1.call('おはよう')
	puts proc_2.call('こんにちは')
	puts proc_3.call('こんばんは')
end

# greetingメソッドに渡すProcオブジェクトを用意する
shuffle_proc = Proc.new { |text| text.chars.shuffle.join }
repeat_proc = Proc.new { |text| text * 2}
question_proc = Proc.new { |text| "#{text}?" }


# 3種類のProcオブジェクトをgreetingメソッドにわたす
greeting(shuffle_proc, repeat_proc, question_proc)
```

#### Proc.newｙとラムダの違い
Procオブジェクトを作る方法は4つある。
Proc.newで作る方法2パターンとラムダで作る方法の2パターン。
```ruby
# Proc.newで作るパターン
Proc.new { |a, b| a + b }
proc { a, b| a + b }
```
```ruby
# ラムダで作るパターン
->(a, b) { a + b }
lambda { |a, b| a+ b}
```
Proc.newとラムダはほぼ同じだが、微妙な違いが大きく分けて2つある。1つは引数の扱い。
以下の単純な呼び出しでは引数の扱いに違いはない。
```ruby
# Proc.newの作成と実行
add_proc = Proc.new { |a, b| a + b }
add_proc.call(10, 20)

# ラムダの作成と実行
add_lambda = ->(a, b) { a + b }
add_proc.call(10, 20)
```
しかし、ラムダはProc.newよりも引数のチェックが厳密になる。
```ruby
# Proc.new の場合（引数がnilでもエラーが起きないようにto_iメソッドを使う）
add_proc = Proc.new { |a, b| a.to_i + b.to_i }
# Proc.newは引数が1つまたは3つでも呼び出しが可能
add_proc.call(10)
add_proc.call(10, 20, 100)

# ラムダの場合
add_lambda = ->(a, b) { a.to_i + b.to_i }
# ラムダは個数について厳密なので、引数が2個ちょうどでなければエラーになる
add_lambda.call(10)
#=> ArgumentError (wrong number of arguments (given 3, expected 2))
add_lambda.call(10, 20, 100)
#=> ArgumentError (wrong number of arguments (given 3, expected 2))
```

### 例題：ワードシンセサイザーの作成
WordSynthクラスの実装は以下のコードを用いる
```ruby
class WordSynth
	def initialize
		@effects = []
	end
	
	def add_effect(effect)
		@effects << effect
	end
	
	def play(original_words)
		peffects.inject(original_words) do |words, effect|
			# 効果を適用する
			effect.call(words)
		end
	end
end
```

#### エフェクトの実装方法を検討する
add_effectメソッドはProcインスタンスを渡す。
Effects.reverseのようなメソッドは、文字列や数値ではなくProcオブジェクトを返すようにする
```ruby
module Effects
	def self.reverse
		# Procオブジェクト（ラムダ）をメソッドの戻り値にする
		->(words) do
			# スペースで分解 > 逆順に並び替え > スペースで連結
			words.split(' ').map(&:reverse).join(' ')
		end
	end
end
```

#### テストコードを準備する
```ruby:test/effects_test.rb
require 'minitest/autorun'
require './lib/effects'

class EffectsTest < Minitest::Test
	def test_reverse
		# とりあえずモジュールが参照できることを確認する
		assert Effects
	end
end
```
```ruby:test/word_synth_test.rb
require 'minitest/autorun'
require './lib/word_synt'
require './lib/effects'

class WordSynthTest < Minitest::Test
	def test_play
		# とりあえずクラスとモジュールが参照できることを確認する
		assert WordSynth
		assert Effects
	end
end
```
```ruby:lib/effects.rb
module Effects
	def self.reverse
		# 実装はあとで
	end
end
```
```ruby:lib/word_synth.rb
class WordSynth
	def play(original_words)
		# 実装はあとで
	end
end
```

#### リバースエフェクトを実装する。
まずはテストコードを書く。
```ruby:test/effects_test.rb
require 'minitest/autorun'
require './lib/effects'

class EffectsTest < Minitest::Test
	def test_reverse
		effect = Effects.reverse
		assert_equal 'ybuR si !nuf', effect.call('Ruby is fun!')
	end
end
```
エラーが発生することを確認する。
```ruby:lib/effects.rb
module Effects
	def self.reverse
		->(words) do
			words.split(' ').map(&:reverse).join(' ')
		end
	end
end
```

#### エコーエフェクトを実装する
まずはテストコードの実装
```ruby:test/effects_test.rb
require 'minitest/autorun'
require './lib/effects'

class EffectsTest < Minitest::Test
	def test_reverse
		effect = Effects.reverse
		assert_equal 'ybuR si !nuf', effect.call('Ruby is fun!')
	end
	
	def test_echo
		effect = Effects.echo(2)
		assert_equal 'RRuubbyy iiss ffuunn!!', effect.call('Ruby is fun!')
		
		effect = Effects.echo(3)
		assert_equal 'RRRuuubbbyyy iiisss fffuuunnn!!!', effect.call('Ruby is fun!')
	end
end
```
テストが失敗するのを確認し、
エコーエフェクトの実装
```ruby:lib/effects.rb
module Effects
	def self.reverse
		->(words) do
			# スペースで分解 > 逆順に並べ替え > スペースで連結
			words.split(' ').map(&:reverse).join(' ')
		end
	end
	
	def self.echo(rate)
		->(words) do
			# スペースならそのまま返す
			# スペース以外ならその文字を指定された回数だけ繰り返す
			words.chars.map { |c| c == ' ' ? c : c * rate }.join
		end
	end
end
```

#### WordSynthクラスの実装とテスト
まずはテストコードの実装
```ruby:test/word_synth_test.rb
require 'minitest/autorun'
require './lib/word_synth'
require './lib/effects'

class WordSynthTest < Minitest::Test
	def test_play_without_effects
		synth = WordSynth.new
		assert_equal 'Ruby is fun!', synth.play('Ruby is fun!')
	end
end
```
テストが失敗するのを確認し、実装コードを書く
```ruby:lib/word_synth.rb
class WordSynth
	def initialize
		@effects = []
	end
	
	def add_effect(effect)
		@effects << effect
	end
	
	def play(original_words)
		@effects.inject(original_words) do |words, effect|
			effect.call(words)
		end
	end
end
```
配列の要素が0個でもinjectメソッドは引数の値（ここではoriginal_words)をそのまま返してくれるので、テストが正常に動作する。
```ruby:test/word_synth_test.rb
require 'minitest/autorun'
require './lib/word_synth'
require './lib/effects'

class WordSynthTest < Minitest::Test
	def test_play_without_effects
		synth = WordSynth.new
		assert_equal 'Ruby is fun!', synth.play('Ruby is fun!')
	end
	
	def test_play_with_reverse
		synth = WordSynth.new
		synth.add_effect(Effects.reverse)
		assert_equal 'ybuR si !nuf', synth.play('Ruby is fun!')
	end
end
```
### Procオブジェクトについてもっと詳しく
Procはcall以外で実行する方法はいくつかある。
```ruby
add_proc = Proc.new { |a, b| a + b}

# callメソッドを使う
add_proc.call(10, 20)
# yieldメソッドを使う
add_proc.yield(10, 20)
# .()を使う。
add_proc.(10, 20)
# [] を使う
add_proc[10, 20]
# === を使って呼び出す
add_proc === [10, 20]
```
===で呼び出せるようになっているのは、case文のwhen節でProcオブジェクトを使えるようにするため。
```ruby
def judge(age)
	# 20より大きければtrueを返すProcオブジェクト
	adult = Proc.new { |n| n > 20 }
	# 20より小さければtrueを返すProcオブジェクト
	child = Proc.new { |n| n < 20 }
	
	case age
	when adult
		'大人です'
	when child
		'子供です'
	else
		'はたちです'
	end
end

judge(25)
judge(18)
judge(20)
```

#### &とto_procメソッド
```ruby
reverse_proc = Proc.new { |s| s.reverse }
# mapメソッドにブロックを渡す代わりに、Procオブジェクトを渡す（ただし&が必要）
['Ruby', 'Java', 'Perl'].map(&reverse_proc)
```
&の役割はProcオブジェクトをブロックと認識させるだけではない。厳密には右辺のオブジェクトに対してto_procメソッドを呼び出し、その戻り値として得られたProcオブジェクトを、ブロックを利用するメソッドに与える。
Procオブジェクト以外でto_procメソッドを持つものがある。1つがシンボル。
```ruby
split_proc = :split.to_proc
aplit_proc
# 引数が１つの場合は 'a-b-c-d e'.splitと同じ（ホワイトスペースで分割する）
split_proc.call('a-b-c-d e')
# 引数が２つの場合は 'a-b-c-d e'.split('-')と同じ（ホワイトスペースで分割する）
split_proc.call('a-b-c-d e', '-')
```
以下のコードが同じになるのだが、内部の仕組みを説明すると、
```ruby
['ruby', 'java', 'perl'].map { |s| s.upcase }
['ruby', 'java', 'perl'].map(&:upcase)
```
1. &：upcaseはシンボルの:upcaseに対してto_procメソッドを呼び出す
2. シンボルの:upcaseがProcオブジェクトに変換され、mapメソッドにブロックとして渡される
3. 上記２ で作ったProcオブジェクトはmapメソッドから配列の各要素を実行時の第１引数として受け取る。第１引数はupcaseメソッドのレシーバとなる。つまり、配列の各要素に対してupcaseメソッドを呼び出す。
4. mapメソッドはProcオブジェクトの戻り値を順に新しい配列に詰め込む
5. 上記３と４　のコンビネーションにより、配列の各要素が大文字に変換された新しい配列がmapメソッドの戻り値になる。

#### Procオブジェクトとクロージャ
　メソッドの引数やメソッドのローカル変数は通常、メソッドの実行が終わると参照できなくなる。
しかし、Procオブジェクト無いで引数やローカル変数を参照すると、メソッドの実行が完了しても引き続き引数やローカル変数にアクセスし続けることができる。
```ruby
def generate_proc(array)
	counter = 0
	# Procオブジェクトをメソッドの戻り値とする
	Proc.new do
		# ローカル変数のcounterを加算する
		counter += 10
		# メソッド引数のarrayにcounterの値を追加する
		array << counter
	end
end

values = []
sample_proc = generate_proc(values)
values

# Procオブジェクトを実行するとgenerate_procメソッドの引数だったvaluesの中身が書き換えられる
sample_proc.call
values #=> [10]

# generate_procメソッド無いのローカル変数counterも加算され続ける
sample_proc.call
values #=> [10, 20]
```
 このようにメソッドが生成されたときのコンテキスト（変数情報など）を保持しているメソッドのことをプログラミング用語でクロージャ（closure, 関数閉包）と言う。
 RubyのブロックやProcオブジェクトはクロージャとして振る舞う。

#### ややこしい２つ目のPrcc.newとラムダの違い
引数の扱いが違っていた。２つ目はちょとｔややこしく、returnとbreakを使った場合の挙動の違い
```def
def proc_return
	# Proc.newでreturnを使う
	f = Proc.new { |n| return n * 10 }
	ret = [1, 2, 3].map(&f)
	"ret: #{ret}"
end

def lambda_return
	# ラムダでreturnを使う
	f = ->(n) { return n * 10 }
	ret = [1, 2, 3].map(&f)
	"ret: #{ret}"
end

proc_return    #=> 10
lambda_return  #=> "ret: [10, 20, 30]"
```
Proc.newではreturnを使うとメソッドを抜ける。
一方、ラムダの場合はメソッドを抜けるのではなく、ラムダ内の処理から抜けるだけ。そのため、mapメソッドのループ処理も途中で中断せず最後まで実行される。
```ruby
def proc_break
	# Proc.new でbreakを使う
	f = Proc.new { |n| break n * 10 }
	ret = [1, 2, 3].map(&f)
	"ret: #{ret}"
end

def lambda_break
	# ラムダでbreakを使う。
	f = ->(n) { break n * 10 }
	ret = [1, 2, 3].map(&f)
	"ret: #{ret}"
end

proc_break    #=>LocalJumpError (break from proc-closure)
lambda_break  #=> "ret: [10, 20, 30]"
```
Proc.newでbreakを使うと例外が発生する。
ラムダの場合は例外が発生しない。ただし、breakを使ってもループ処理は中断されず、最後まで実行される。
returnとbreakの挙動の違いが非常にややこしいのでわざわざ積極的に使う理由はない。
Proc.newやラムダの中でreturnやbreakを使わずに済むロジックを検討する。



## 第１１章 Rubyのデバッグ技法を身につける

### よく発生する例外クラスとその原因

#### NameError
未定義のローカル変数や定数、privateメソッドなどを呼び出したときに発生する。
単純なタイプミスや外部ファイルや外部ライブラリのrequireを忘れている場合にも発生する。

#### NoMethodError
存在しないメソッドを呼び出そうとした場合に発生
- 単純なタイプミス
- レシーバの型が想定していた型と異なる(文字列ではなくシンボルになっていた場合など）
- レシーバが想定に反してnilになっている。

#### TypeError
TypeErrorは期待しない型（クラス）がメソッドの引数に渡されたときに発生する。

#### ArgumentError
引数の数が違ったり、期待する値ではなかったりするときに発生。

#### ZeroDivisionError
整数を0で除算（割り算）しようとしたときに発生する。

#### SystemStackError
システムスタックが溢れたときに発生する。とくに間違ってメソッドを再帰呼び出しした場合に発生する。
以下は再帰呼び出ししたために無限ループしてしまうコード例
```ruby
class User
	# 省略
	
	# def name=(name)のように書くつもりがうっかり下記間違えた
	def name
		# 右辺のnameは引数や変数ではなく、このnameメソッド自身になるので無限ループする
		@name = name
	end
end
user = User.new
user.name  #=>SystemStackError (stack level too deep)
```
#### LoadError
requireやloadの実行に失敗したときに発生する。

#### SyntaxError(syntax error)
構文エラーendやカンマの数に過不足がある、丸括弧や中括弧がちゃんと閉じられていないといった原因が考えられる。

#### printデバッグ
putsとpの使い分けもできるようになると便利
たとえばputsメソッドは戻り値がｎｉｌになるが、pメソッドは引数がそのまま戻り値になるので、pメソッドを使うと次のようにターミナルへの出力と変数への代入を一度に行える。
```ruby
def calc_fare(ticket)
	from = STATIONS.index(tikcket.stamped_at)
	to = STATIONS.index(@name)
	# to - from の結果をターミナルに出力しつつ、変数distanceに代入する
	distance = p to - from
	FAARES[distance - 1]
end
```

#### tapでメソッドチェーンをデバッグする
```ruby
# ブロック引数のsには、tapメソッドのレシーバ（ここでは文字列の"hello"）が入る
a = 'hello'.tap { |s| puts "<<#{s}>>" }

# tapメソッドはレシーバをそのまま返す（つまり a = 'hello'と同じ結果になる）

#　メソッドチェーンを使っているこのコードをデバッグしたい
'#043c78'.scan(/\w\w/).map(&:hex)

# tapメソッドを使って、scanメソッドの戻り値をターミナルに表示する
'#043c78'.scan(/\w\w/).tap { |rgb| p rgb }.map(&hex)
```

#### ログにデバッグ情報を出力する
以下はRailsでログ出力するコード例
```ruby
class User < ApplicationRecord
	def facebook_username
		info = facebook_auth.auth_info.info
		# ログに変数info.nameの値を出力する
		logger.debug "[DEBUG] info.name : #{info.name}"
		info.name
	end
end
```

#### デバッガ(Byebug)を使う
Byebugという外部ライブラリ（gem）が使われることが多い。
```bash
gem install byebug
```

デバッガを起動させて使うには、対象ソースコードの中に任意の場所に入力する
`require 'byebug'; byebug`
そのあとは、コマンドで進めたりする。

#### ライブラリのコードを読む
ライブラリのコードまで調べることもある。そんなときは、Methodクラスのsource_locationメソッドを使って調べることができる
Railsのunderscoreというメソッドがどこのファイルで定義されているのか確認する例
```ruby
# unserscoreメソッドは文字列をスネークケースに変換するメソッド
'OrderItem'.underscore #=> "order_item"

# このメソッドが定義されているのはactivesupport gem のinflections.rbの118行目
'OrderItem'.method(:underscore).source_location
```


## 第12章 Rubyに関するその他のトピック

### ファイルやディrクトリの扱い
標準ライブラリにはディレクトリを扱うクラスがいくつかある。
- File
- Dir
- FileUtils
- Pathname
```ruby
# FileクラスとDirクラスは組み込みライブラリなので、requireなしでOK
# カレントディレクトリに"secret.txt"が存在するか？
File.exists?(./secret.txt)

# カレントディレクトリに"secret_folder"が存在するか？
Dir.exists?('./secret_folder')

# libディレクトリにあるfizz_buzz.rbの行数をターミナルに表示する
File.open('./lib/fizz_buzz.rb', 'r') do |f|
	puts f.readline.count
end

# libディレクトリ位にhello_world.txtを作成して文字を書き込む
File.open('./lib/hello_world.txt', 'w') do |f|
	f.puts 'Hello, world'
end

# FileUtilsクラスはrequireしてから使える.基本的なファイル操作を集めたモジュール
require 'fileutils'
# libディレクトリのhello_world.txtをhello_world.rbに移動(リネーム)する
FileUtils.mv('./lib/hello_world.txt', './lib/hello_world.rb')

# Pathnameクラスはパス名をオブジェクト指向らしく扱うクラス
require 'pathname'

# カレントディレクトリ配下にあるlibディレクトリを表すオブジェクトを作る
lib = Pathname.new('./lib')

# ファイルか？
lib.file?

# ディレクトリか?
lib.directory?

# libディレクトリ配下にあるsample.txtへのパス文字列を作る
# （区切り文字のスラッシュは自動的に付与される）
lib.join('sample.txt).to_s
```
モジュールの詳しい使い方は公式ドキュメントを参考。

#### Column requireの単位はライブラリ
```ruby
# Kernelモジュールのopenメソッドは通常URLは開けない（ファイルを開くときに使用するメソッド）
open 'http://example.com'

# ただし、open-uriライブラリをrequireするとURLが開けるようになる
require 'open-uri'
open 'http://example.com'
```
Rubyの標準ライブラリの一覧と、それらをrequireして使えるようになるクラス／モジュールやメソッドについて
https://docs.ruby-lang.org/ja/latest/library/index.html


### 特定の形式のファイルを読み書きする
CSV、JSON、YAMLといった特定形式のファイルやテキストデータを読み書きするライブラリも用意されている。

#### CSV
 CSVファイルを読み書きする場合はCSVクラスが使える
```ruby
require 'csv'

# CSVファイルの出力
CSV.open('./lib/sample.csv', 'w') do |csv|
	# ヘッダ行を出力する
	csv << ['Name', 'Email', 'Age']
	# 明細行を出力する
	csv << ['Alice', 'alice@example.com', 20]
end

# タブ区切りのCSV（TSV）ファイルを読み込む
CSV.foreach('./lib/sample.tsv', col_sep: "\t") do |row|
	# 各行について、1列目から3列目の値をターミナルに表示する
	puts "1: #{row[0]}, 2: #{row[1]}, 3: #row[2]}"
```

#### JSON
JSONはJavaScriptと互換性のあるテキストフォーマットの一種。シンプルかつ軽量にオブジェクトの内容を表現できるので、さまざまな言語やWebサービス感でデータを交換するときによく使われる。
```ruby
# json ライブラリをrequireすると配列やハッシュでto_jsonメソッドが使えるようになる
require 'json'

user = {name: 'Alice', email: 'alice@example.com', age: 20 }

# ハッシュをJSON形式の文字列に変換する（Rubyのハッシュに似ているがこれはJSON形式）
user_json = user.to_json
puts user_json

# JSON文字列をバースしてハッシュに変換する（キーはシンボルではなく文字列になる）
JSON.parse(user_json)
```

#### YAML
　YAMLは”YAML Ain't a Markup Language”の略で、インデントを使ってデータの階層構造を表現するテキストフォーマットの一種。Railsの設定ファイルなどでもつかわれている。
```ruby
require 'yaml'

# YAML形式のテキストデータを用意する
yaml = <<TEXT
alice:
	name: 'Alice'
	email: 'alice@example.com'
	age: 20
TEXT

# YAMLテキストをバースしてハッシュに変換する
users = YAML.load(yaml)

# ハッシュに新しい要素を追加する
users['alice']['gender'] = :female

# ハッシュからYAMLテキストに変換する
puts YAML.dump(users)
```

### Rake
　RakeはRubyで作られているビルドツール。実際にはビルドに限らず、「何かしらのまとまった処理（＝タスク）」を簡単に実行するためのツールとして使われることも多い。

#### Rakeの基本的な使い方
```ruby
# hello_worldという名前のタスクを定義する
task :hello_world do
	# ブロックの中がタスクとして実行される処理になる
	puts 'Hello, world!'
end
```
```bash
$ rake hello_world
Hello, world!
```
タスクにはdescメソッドを使ってタスクの説明を入れることもできる。
```ruby
desc 'テスト用のタスク'
task :hello_world do
~~~
```
`rake -T` というコマンドを入力すればタスクの一覧が説明付きで表示される。
名前空間（ネームスペース）を使ってタスクを整理（グループ分け）することもできる。
`namespace :my_tasks do`

#### Rakeを使ったテストの一括実行
Rakeではよく使われるタスクが予め用意されている。
```ruby
require 'rake/testtask'

Rake::TestTask.new do |t|
	# testディレクトリ以下にある、_test.rbという名前で終わるファイルを実行対象とする。
	t.pattern = 'test/**/*_test.rb'
end

task default: :test
```


