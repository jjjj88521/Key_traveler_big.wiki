
Swiper 輪播套件

### Swiper.js

這是一個 JS 的輪播套件，載入套件，撰寫基本 HTML 結構、JS 設定，即可製作出簡易的輪播效果，大家可以嘗試運用看看。

從 [Get Started 頁面](https://swiperjs.com/get-started/) 就可以看到要使用此套件有哪些引入方法，這邊我們就先嘗試使用 [CDN](https://swiperjs.com/get-started#use-swiper-from-cdn) 載入。

![](https://hackmd.io/_uploads/BJHlwY-Lh.png)
```htmlembedded=
<!-- 貼到 <head> 內 -->
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/swiper@9/swiper-bundle.min.css"
/>

<!-- 貼到 </body> 之前 -->
<script src="https://cdn.jsdelivr.net/npm/swiper@9/swiper-bundle.min.js"></script>
```
> 使用 Codepen 可以直接將 `href`、`src` 內連結分別貼至 Settings CSS、JS 區塊「Add External Stylesheets/Pens」內（詳細可以再觀看下方範例）

接下來了解基本使用方式：

1. 基本 [HTML 架構](https://swiperjs.com/get-started#add-swiper-html-layout)
   ```htmlembeded=
   <!-- Slider main container -->
    <div class="swiper">
      <!-- Additional required wrapper -->
      <div class="swiper-wrapper">
        <!-- Slides -->
        <div class="swiper-slide">Slide 1</div>
        <div class="swiper-slide">Slide 2</div>
        <div class="swiper-slide">Slide 3</div>
        ...
      </div>
      <!-- If we need pagination -->
      <div class="swiper-pagination"></div>

      <!-- If we need navigation buttons -->
      <div class="swiper-button-prev"></div>
      <div class="swiper-button-next"></div>

      <!-- If we need scrollbar -->
      <div class="swiper-scrollbar"></div>
    </div>
   ```
   > 最外層以 div `.swiper` 包覆，是整個 swiper 的容器
   > swiper 的內容都放在 `.swiper-wrapper` 中，每個 swiper-slide 是一個輪播項目
   > 下方 pagination 分頁、navigation buttons 左右箭頭按鈕、scrollbar 滾動條，視需求加入
   > 
2. [初始化設定](https://swiperjs.com/get-started#swiper-css-styles-size)
    CSS：
    如果沒有特別需要限制 swiper 的範圍，可以不需設定，使其自適應即可
    ```css=
    .swiper {
      width: ...;
      height: ...;
    }
    ```
    JS：
    運用 `new Swiper()` 建立 swiper 實體，
    `new Swiper()` 有兩個參數：
    - 第一個參數為字串，需填入欲套用輪播效果的 swiper 容器，以上述基本結構為例，swiper 容器為 `.swiper`
    - 第二個參數為物件，非必填，可以填入想調整的選項
   ```javascript=
    const swiper = new Swiper('.swiper', {
    
      // 分頁、左右箭頭、滾動條若有使用則必需設定          
      // 分頁   
      pagination: {
        el: '.swiper-pagination',
      },
      // 左右箭頭    
      navigation: {
        nextEl: '.swiper-button-next',
        prevEl: '.swiper-button-prev',
      },
      // 滾動條
      scrollbar: {
        el: '.swiper-scrollbar',
      },
    });
   ```

此時就可以簡單呈現出一個輪播效果，觀看[範例](https://codepen.io/hexschool/pen/KKGYjGN)

接下來可以嘗試觀看 [Parameters](https://swiperjs.com/swiper-api#parameters)、[Modules](https://swiperjs.com/swiper-api#parameters)，自行調整看看相關設定
