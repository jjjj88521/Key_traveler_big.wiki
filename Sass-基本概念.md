# Sass
目的:管理Css
背景:2007年發明，2011~2013開始發揚光大在台灣
與css不同之處:
![](https://hackmd.io/_uploads/BkxTyeFHn.png)
![](https://hackmd.io/_uploads/SkDceeFr2.png)
![](https://hackmd.io/_uploads/ByJAletBn.png)

CSS,SCSS,SASS格式差異:

![](https://hackmd.io/_uploads/ry5FZxtH3.png)

SCSS格式教學:
1.後代選擇器會包在父代選擇器裡面
![](https://hackmd.io/_uploads/BJo6BlYr3.png)

SASS編譯方式:

![](https://hackmd.io/_uploads/HJw9ulYS3.png)

# SCSS - Sass 變數常用語法一鍵設定

* 為什麼要學變數?
為了快速修改網頁

![](https://hackmd.io/_uploads/rkXkUzFHh.png)
![](https://hackmd.io/_uploads/r1r6UztSh.png)
![](https://hackmd.io/_uploads/S1hxwGKHh.png)

* 常見變數編譯錯誤
1.記得加上分號
2.驗宣告變數時盡量在前面做宣告

* 變數格式-變數搭配加減乘除好方便
![](https://hackmd.io/_uploads/SJHnKfYB3.png)

* 字串管理-將常見字串統一整合的小技巧
需要用雙引號或單引號包起來

![](https://hackmd.io/_uploads/Hy8W3ftrh.png)

* 調出想要的顏色，藉由 darken、lighten 顏色功能就能輕鬆達到

![](https://hackmd.io/_uploads/H1asm3srh.png)

* 從基礎到進階的變數管理技巧

*  import - 要將 Sass 學得淋漓盡致，你不能不會 import
![](https://hackmd.io/_uploads/ry_mh2oBn.png)
![](https://hackmd.io/_uploads/Sy-ga2or3.png)
![](https://hackmd.io/_uploads/rytQphoHh.png)
![](https://hackmd.io/_uploads/ryFT0nirh.png)

* 常見問題解析
沒加分號

![](https://hackmd.io/_uploads/S1qtxpjH3.png)

順序放反，宣告變數放後面

![](https://hackmd.io/_uploads/SkVhgpirh.png)

* CSS Reset - 你知道 meyerweb 與 Normalize 的差異嗎？
其實沒有一定，工程師用myerweb它會清除所有的樣式，設計師用Normalize他會保留一些樣式但會清除瀏覽器的格式。

* 整合 Reset 流程

![](https://hackmd.io/_uploads/rJCuSpor2.png)

下載官網(https://necolas.github.io/normalize.css/)
要匯入的時候記得副黨名改成scss然後最前面要加 _ 線

* import 總結
1.選擇器可以做巢狀結構

![](https://hackmd.io/_uploads/BkQKvpjSn.png)

2.可以設定變數

![](https://hackmd.io/_uploads/ByfjPajr2.png)

3.sass @import 可以分門別類的管理檔案

![](https://hackmd.io/_uploads/HJ0_uTiB3.png)

4.有加底線的不會轉成CSS，沒加底線的會

## 其他功能
(一)繼承 @extend
(1)
在 SCSS 中，繼承（Inheritance）是一種機制，它允許你將一個選擇器的屬性和樣式應用到另一個選擇器上，以減少重複的代碼和提高代碼的可維護性。這種繼承機制使得你可以定義一個基本的選擇器，並將其屬性樣式應用到其他選擇器中，而不需要重複編寫相同的樣式。
```=SCSS
// 定義一個基本樣式
.btn {
  padding: 10px 20px;
  font-size: 14px;
  border: none;
  border-radius: 4px;
}

// 繼承基本樣式並添加特定樣式
.primary-btn {
  @extend .btn;  // 繼承 .btn 的樣式
  background-color: blue;
  color: white;
}

.secondary-btn {
  @extend .btn;  // 繼承 .btn 的樣式
  background-color: gray;
  color: black;
}

```
(2)
加上%為專門被繼承的樣式。在 SCSS 中，% 符號用於定義一個佔位符（Placeholder）。佔位符類似於抽象的選擇器，它只包含樣式定義，但不會直接生成對應的 CSS。佔位符的作用是供其他選擇器繼承使用，以避免在 CSS 中重複生成冗餘的代碼。
```=css
// 定義一個佔位符
%btn-placeholder {
  padding: 10px 20px;
  font-size: 14px;
  border: none;
  border-radius: 4px;
}

// 使用佔位符
.btn {
  @extend %btn-placeholder;
  background-color: blue;
  color: white;
}
```
(3)收集來的位置為設定的位置，一般建議放上面

(二)function
1.當談到 SCSS 中的函數（Function）時，函數允許您執行一些操作並返回結果，這樣可以在 CSS 屬性值的計算和轉換上提供更多的靈活性。您可以使用內置的 SCSS 函數或創建自己的自定義函數來實現所需的功能。
```=css
@function calculate-padding($multiple:1) {//:1為預設值，如果不寫預設為1
  @return $multiple * 10px;  // 假設每個倍數對應的像素值為 10px
}

.box {
  padding: calculate-padding(2);  // 計算 padding 的值並應用
}

```
2.可以多個參數
```=css
@function calculate-padding($multiple:1,$root) {//:1為預設值，如果不寫預設為1
  @return $multiple * $root;  // 假設每個倍數對應的像素值為 10px
}

.box {
  padding: calculate-padding(2,10px);  // 計算 padding 的值並應用
}
```

(三)mixin
1.可以跟@extend做對比，extend是共用一份，mixin是產好幾份，但不要拿來當繼承用
https://codepen.io/achen224/pen/aKKgwb
```=css

$baseSize: 12px;
$baseLineSize: 10px;
$sizeLevel: 4px;
$paddingLevel: 1.2;
@function font($level: 0) {
  @if $level < 0 {
    $level: 0;
  }
  @return $baseSize + $sizeLevel * round($level);
}

@function rhythm($size) {
  @return ceil($size * $paddingLevel / $baseLineSize) * $baseLineSize;
}

@mixin font($level: 1, $line-height: auto) {
  $size: font($level);
  $line: rhythm($size);

  font-size: $size;
  @if $line-height == auto or $line-height < $line {
    line-height: $line;
  } @else {
    line-height: $line-height;
  }
}

@function line($count: 1, $baseLineHeight: 10px) {
  @return $baseLineHeight * $count;
}

@for $i from 0 through 5{
  .level#{$i}{
    @include font($i);
    margin: line($i/2) auto;
  }
}
```
> Ref: https://israynotarray.com/SCSS/20190421/968240674/


# SCSS - Sass/CSS 設計模式 - 教您最實用的網頁收納術

* Sass/CSS 模組化簡介 - 打破你對設計模式的無限想像
剛開始學習的時候就像下面的CSS簡單好懂
![](https://hackmd.io/_uploads/S12ZE-pHn.png)
上手之後就像下面的桌子一樣，沒收納很難上手
![](https://hackmd.io/_uploads/Syv8EbTBh.png)
所以要學收納術，該去哪的就去哪
![](https://hackmd.io/_uploads/rkqoNb6H2.png)
最終目的

----
 * SMACSS - 最好入門的設計模式介紹
 * http://smacss.com/

*  SMACSS - 教您用 Base 打好地基 (上)
1.全站設定，如需要客製化再去蓋
![](https://hackmd.io/_uploads/HJkJ_bpB2.png)

* SMACSS - 教您用 Base 打好地基 (中)
1.reset 盡量不改
2.客製化樣式盡量放在base上，全站設定也要放同一起
![](https://hackmd.io/_uploads/SyeM_W6rh.png)
![](https://hackmd.io/_uploads/H1wwuZaSh.png)

* SMACSS - 教您用 Base 打好地基 (下)
1.pure.css(https://purecss.io/)
特色最簡易之樣式把常見的base和reset寫出來

*  SMACSS - Layout 佈局管理 (上)
![](https://hackmd.io/_uploads/Hk9u5iyI3.png)
![](https://hackmd.io/_uploads/Hy569jJUn.png)

*  SMACSS - Layout 佈局管理 (下)
如果是共用格式的話class命名可以用前綴詞來命名像是layout(l)
ex: l-list,l-a,l-title,l-card

* 為何 CSS/Sass 需要模組化？
避免相似重命的類似程式碼像是
![](https://hackmd.io/_uploads/rJWQ7XxIh.png)

* SMACSS - 模組化核心語法
會有一個基礎版型的clss，然後再針對不同樣式的class模組化，
有需要時再套用即可
![](https://hackmd.io/_uploads/SkFxSXeLh.png)

* SMACSS - 元件觀念講解
不管其命方式為何(module components 元件 組件 模組化)，其最終觀念就是增加子模組

* SMACSS - 載入按鈕模組流程(以pure.css)舉例
1.https://purecss.io/
customiz=>
![](https://hackmd.io/_uploads/S13RdXgI2.png)

2.找到button模組，右鍵另存新檔，檔名改成scss可以用的格式(前面加底線)
![](https://hackmd.io/_uploads/H18NKQlI2.png)

* SMACSS - HTML 標籤優化
*方便HML語意化調整-CSS盡量不指定HTML tag
![](https://hackmd.io/_uploads/Bk32iBzI3.png)

*  OOCSS - 讓結構更加乾淨
![](https://hackmd.io/_uploads/BJEIhBM8h.png)
![](https://hackmd.io/_uploads/r1aEWIG8n.png)

* OOCSS - 容器與內容分離
![](https://hackmd.io/_uploads/BklHNLz8h.png)

* OOCSS - 容器與內容分離 - 以格線系統設計為例
(https://960.gs/demo.html)
![](https://hackmd.io/_uploads/HkG3S8M83.png)

* OOCSS - 樣式與結構分離
![](https://hackmd.io/_uploads/r1EIuLM8h.png)
![](https://hackmd.io/_uploads/BkW19LfLn.png)

