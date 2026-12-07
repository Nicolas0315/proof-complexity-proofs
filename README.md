# Pebbling 矛盾と Tseitin 矛盾の証明

証明複雑性で使われる二つの論理式族について、一般の場合の充足不能性を示します。Pebbling 矛盾は単位解消で、Tseitin 矛盾は二元体上の加算で反駁します。

## Pebbling 矛盾

有限の有向非巡回グラフを $G=(V,E)$ とし、出次数 0 の頂点 $z$ を一つ選びます。各頂点 $v$ にブール変数 $x_v$ を割り当て、$P(v)=\{u\in V:(u,v)\in E\}$ を $v$ の直前の頂点の集合とします。

式 $\operatorname{Peb}(G,z)$ は、各 $v\in V$ についての節 $C_v$ と、終点の節 $\neg x_z$ の連言です。

$$
C_v=x_v\lor\bigvee_{u\in P(v)}\neg x_u.
$$

$v$ が始点なら $P(v)$ は空で、$C_v$ は単位節 $x_v$ です。それ以外の頂点の節は、直前の頂点がすべて真なら $v$ も真であることを要求します。

### 単位解消による反駁

頂点をトポロジカル順に処理します。始点の単位節 $x_v$ は初期節として与えられます。始点以外の頂点 $v$ を処理するとき、すべての $u\in P(v)$ は先に処理されているので、単位節 $x_u$ を使用できます。$u$ ごとに $x_u$ と現在の節を解消し、$\neg x_u$ を一つずつ取り除くと、最後に $x_v$ が残ります。

この手続きで $x_z$ が得られ、$\neg x_z$ と解消すると空節 $\Box$ が得られます。したがって $\operatorname{Peb}(G,z)$ は充足不能です。各頂点の導出済み単位節を再利用するこの反駁は、$\sum_{v\in V}|P(v)|+1=|E|+1$ 回の解消推論で済みます。この回数は、この反駁で行う推論の数です。

### 例

$a\to z$ と $b\to z$ の二辺を持つ DAG では、初期節は $a$、$b$、$\neg a\lor\neg b\lor z$、$\neg z$ です。伝播節を $a$ と解消して $\neg b\lor z$、次に $b$ と解消して $z$、最後に $\neg z$ と解消して $\Box$ を得ます。

原典の定義 3.12 では終点が一意であると仮定しています。ここでは、終点が複数ある DAG にも同じ証明を適用できるよう、終点を一つ選ぶ形に一般化しています。[Ben-Sasson and Nordström, *Understanding Space in Proof Complexity*, 定義 3.12](https://jakobnordstrom.se/docs/publications/UnderstandingSpaceECCC.pdf#page=22)

## Tseitin 矛盾

有限の単純無向グラフを $G=(V,E)$ とし、頂点の電荷 $\chi(v)\in\mathbb F_2$ を $\sum_{v\in V}\chi(v)=1$ となるように選びます。各辺 $e$ に変数 $x_e\in\mathbb F_2$ を割り当てます。各頂点 $v$ の制約は、$v$ に接続する辺の集合を $\delta(v)$ として、次で与えられます。

$$
\sum_{e\in\delta(v)}x_e=\chi(v)\quad\text{in }\mathbb F_2.
$$

### パリティによる反駁

全頂点の式を $\mathbb F_2$ 上で足します。各辺には相異なる二つの端点があるため、左辺に各 $x_e$ がちょうど二回現れます。よって左辺は $\sum_{e\in E}(x_e+x_e)=0$、右辺は仮定から $1$ です。任意の充足割当てが $0=1$ を満たすことになるため、制約系は充足不能です。

CNF にするには、各頂点でパリティ条件に違反する局所割当てを列挙し、その割当てでだけ偽になる節を一つずつ加えます。具体的には、違反割当てが $x_e=0$ とする辺にはリテラル $x_e$ を、$x_e=1$ とする辺には $\neg x_e$ を取り、それらの論理和を節とします。この CNF と元の XOR 制約系は同じ割当てを許すため、CNF も充足不能です。

このパリティの議論は CNF の充足不能性を示します。解消反駁を構成するには、CNF の節から解消規則で空節を導く必要があります。

### 例

三角形では三辺に $x_1,x_2,x_3$ を割り当て、三頂点の電荷を順に $1,0,0$ とできます。

$$
x_1\oplus x_2=1,\qquad x_1\oplus x_3=0,\qquad x_2\oplus x_3=0.
$$

三式を XOR すると左辺が $0$、右辺が $1$ になります。

定義 4.1 はパリティ制約の CNF 符号化を与え、定理 4.3 はグラフの正則性と辺拡大性を仮定したときの解消空間の下界を示します。[Filmus et al., *From Small Space to Small Width in Resolution*, §4](https://jakobnordstrom.se/docs/publications/SpaceGeqWidth_ToCL.pdf#page=9)
