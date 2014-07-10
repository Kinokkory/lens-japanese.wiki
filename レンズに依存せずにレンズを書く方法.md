`lens`（このパッケージのことです）の魔法の一つは、レンズ（概念のほうです）を `lens` に実際に依存することなく書くことができるという点です。

このページは。依存関係を最小にしながら `lens` と互換性のあるレンズを追加したいパッケージの管理者のためのガイドです。ここでは `lens` の基本的な型をすべて扱っています――レンズ、プリズム、アイソ、トラヴァーサル、フォールド、ゲッタ、~~セッタ~~、~~リヴュー~~、~~アクション~~、~~モナディック・フォールド~~です。

以下、さまざまなガイドが、必要な依存関係の順番で並んでいます。

**インライン化についての注意**。一般に、レンズ的な関数はすべて、積極的に `INLINE` 化されることで最高のパフォーマンスを出します。GHC はモジュール内ではインライン化を推測できますが、他のモジュールでもインライン化されるように、すべてのレンズ的な関数に `INLINE` プラグマを付けることをお勧めします。（エドワード＝クメットより：全部を INLINE 化してください。レンズは本当に本当にインライン化が必要なのです。）

レンズ
======

**依存関係無し。**

もっとも単純なインターフェースがレンズです。レンズはデータ型のレコードフィールド、あるいは内部構造の一部を公開するのに便利です。レンズの型は

```haskell
type Lens s t a b = Functor f => (a -> f b) -> s -> f t
```

です。これは `Data.Traversable.traverse` にとてもよく似ていますが、型注釈に書かれたスロットを操作するとは限らないトラヴァーサルとすることもできます。レンズは `Traversable` のインスタンスを書くのとかなり同じ感じで書くことができますが、その際 `Functor` のインターフェースしか使いません。

```haskell
data State = State !Word8 !Word8

-- _word1 :: Lens' State Word8
_word1 :: Functor f => (Word8 -> f Word8) -> State -> f State
_word1 inj (State wa wb) = flip State wb <$> inj wa
{-# INLINE _word1 #-}
```

一般に、`inj :: a -> f b` 関数を、レンズを使う際にあなたの型のあなた注目している部分に適用して、さらに `fmap` を使って `Functor` の内部にある型を再構築しなければなりません。

トラヴァーサル
==============

**依存関係無し。**

あなたの型のうちの、互いに似た型を持ついくつかの部分への逐次的なアクセスを提供したいならば、`Traversal` を作ってください。このテクニックは `Applicative` によって得られるより強い力を使えるという一般性を除いて、`Lens` と同じです。`Traversal` 型は

```haskell
type Traversal s t a b = Applicative f => (a -> f b) -> s -> f t
```

です。したがって、`inj` 関数は `Applicative` を与え、それゆえ型を再構築することなく繰り返し使うことができるのです。

```haskell
data State = State !Word8 !Word8

-- traverseWords :: Traverasl' State Word8
traverseWords :: Applicative f => (Word8 -> f Word8) -> State -> f State
traverseWords inj (State wa wb) = State <$> inj wa <*> inj wb
{-# INLINE traverseWords #-}
```

レンズのように、（当然でしょうけれども）これは `Traversable` のインスタンスを書くのと似ていますが、`(<*>)` を使えるのでさらに近いといえます。

ゲッタ
======

**（技術的には）`tagged`, `transformers`, `transformers-compat`, `mtl` を含んでいる `contravariant` に依存しますが……**

ゲッタはたいていパッケージの管理者にとって定義してもあまり便利ではありません。大きい型からその部分へ対応付ける関数を定義しているならば、レンズのユーザは `to :: (s -> a) -> IndexPreservingGetter s a` を使ってただちにゲッタを作れます。

Fold
====

**`tagged`, `transformers`, `transformers-compat`, `mtl` を含んでいる `contravariant` に依存します。**

フォールドはトラヴァーサルをまとめたものです。フォールドは、まとめの値に `inj` を適用すると元の型を再構築できない場合に生じます。しかしそれでも、フォールドは再構築された型を「含む」`Functor` を結果として返す型を持っています。

```haskell
type Fold s a = 
    (Contravariant f, Applicative f) => (a -> f a) -> s -> f s
```

フォールドを書くためには `Contravariant` と `Applicative` のインスタンスの両方によって得られるトリックを使います――これらは、奇妙な内部関数をあなたに書かせることで、引数 `f` が幽霊型 (phantom) になるように強制します。
```haskell
import Data.Functor.Contravariant (contramap)

coerce :: (Contravariant f, Applicative f) => f a -> f b
coerce = contramap (const ()) . fmap (const ())
{-# INLINE coerce #-}
```

これを使うと構造全体を再構築するという通常の義務を無視できます。

```haskell
data State = State !Word8 !Word8

-- mixing :: Fold State Word8
mixing :: 
  (Contravariant f, Applicative f) => (Word8 -> f Word8) -> State -> f State
mixing inj (State wa wb) = coerce . inj $ wa `xor` wb
{-# INLINE mixing #-}
```

アイソ
======

**`tagged`, `comonad`, `transformers`, `containers`, `deepseq`, `array`, `nats` を含んでいる `profunctors` に依存します。**

アイソは二つの型の間の同型です。これは同じ型について2つの表し方があり（公開しているアクセスのパターンや様相が互いに異なっていてもよい）、なおかつ互いに逆関数である2関数 `to :: A -> B` と `fro :: B -> A` があるときには、いつでも便利です。

```haskell
type Iso s t a b =
  (Profunctor p, Functor f) => p a (f b) -> p s (f t)
```

アイソは、`to` と `fro` の2関数と

```haskell
dimap :: Profunctor p => (s -> a) -> (b -> t) -> p a b -> p s t`
```

を使えば簡単に作れます。

例えば、ずっと使っている例である `State` は `Word8` のペアと同型です。

```haskell
data State = State !Word8 !Word8

-- asAPair :: Iso' State (Word8, Word8)
asAPair :: (Functor f, Profunctor p) =>
           p (Word8, Word8) (f (Word8, Word8)) -> p State (f State)
asAPair = dimap (\(State wa wb) -> (wa, wb)) (fmap $ uncurry State)
{-# INLINE asAPair #-}
```

なお、ふたつめの関数で `fmap` を使っているのは、同型の証拠を `Functor` へと持ち上げるために必要だからです。

プリズム
========

**`tagged`, `comonad`, `transformers`, `containers`, `deepseq`, `array`, `nats` を含んでいる `profunctors` に依存します。**

プリズムはたいてい和型のひとつのブランチを対象としています。プリズムとなるためには、注目しているブランチへの "maybe" なアクセスを出来て、*かつ*対象の型を見直すことで全体を再構築できなければなりません。

プリズムは型

```haskell
type Prism s t a b = (Choice p, Applicative f) => p a (f b) -> p s (f t)
```

を持っています。和型を使った新たな例を作りましょう。プリズムはアイソのように作れますが、私たちの同型はある方向だけに限られているので、`Choice` の制約はその柔軟性をもたらすために使われます。

```haskell
data Doing a = Done a | Doing (Doing a)

-- profunctors パッケージからの right' を使っています
-- 
--   class Profunctor p => Choice p where
--     right' :: p a b -> p (Either c a) (Either c b)
--     ...

-- _Done :: Prism' (Doing a) a
_Done :: (Choice p, Applicative f) => p a (f a) -> p (Doing a) (f (Doing a))
_Done = dimap to fro . right' where
  to (Done a)    = Right a
  to x           = Left x
  fro (Left it)  = pure it
  fro (Right fa) = Done <$> fa
{-# INLINE _Done #-}
```

ここで、自由なのは `to` と `from` の `Right` に関する分岐に限られます。実際、このパターンは、たいていプリズムを作るために使われる `lens` の `prism` 関数によって完全に捕捉されます。多くのプリズムを定義しているのならば、あなたのライブラリにこの関数をヘルパー関数として簡単に含めることができます。

```haskell
prism :: 
  (Choice p, Applicative f) => 
  (b -> t) -> (s -> Either t a) -> p a (f b) -> p s (f t)
prism bt seta = dimap seta (either pure (fmap bt)) . right'
{-# INLINE prism #-}
```

---

**すべきこと**

1. これを一般化し、`s t a b` の4引数について定式化すること。

2. 他の型の説明も書き上げること。

***

このページは [https://github.com/ekmett/lens/wiki/How-can-I-write-lenses-without-depending-on-lens%3F](https://github.com/ekmett/lens/wiki/How-can-I-write-lenses-without-depending-on-lens%3F) 4 Sep 2013 版の日本語訳です。
