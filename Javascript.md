# Javascript  

學習內容 https://developer.mozilla.org/zh-TW/docs/Web/JavaScript/Guide/Grammar_and_types#%E5%AE%A3%E5%91%8A%EF%BC%88declarations%EF%BC%89

## 宣告

var 宣告一個能隨機更改其內容的變數

let 宣告一個可隨意更改其內容的區塊區域變數

const 宣告一個只可讀取的不可變常數

## 變數

在 JavaScript 中，變數必須使用字母（letter）、下底線（ _）、錢號（$）作為開頭；

後面的字員組成可以包含數字（0-9）。JavaScript 是區分大小寫（case secsitive）的，大寫字母（'A' ~ 'Z'）和小寫字母（'a' ~ 'z'）皆可使用且不相等。

## 定義變數

使用 var 可以用來定義區域以及全域變數 ex: var x=29

直接指定一個值給該變數，不過只可以用來定義區域變數 ex: x=29

透過保留字 let，舉例來說：let y = 13，let可以用來定義區塊裡的區域變數。可以參考變數區域的章節。

## 變數取值

變數可以透過 var 或是 let 來定義，如果尚未指定數值給該變數，那麼該變數的值會是undefined。如果嘗試去存取未定義的變數，會跳出 ReferenceError 的例外。

被賦予 undefined 的變數在布林取值下都是false， 也可以用此判斷數字是否被給值或用來判斷程式的正確性。

## 全域變數&區域變數

當我們在函式外宣告一個變數時，這個變數會是一個全域變數  (global variable), 因為在這份程式文件裡面的所有程式碼都可以使用到這個變數。

但當我們只在函式內宣告變數時，這變數是區域變數 (local variable)，因為變數只會在函式內被使用到，一旦跳出涵式便不可讀取其值

“==”運算符表示抽象相等；“===”表示恆等，即嚴格相等

## 資料結構與型別

Boolean 裡面只有兩種型態:true and false.

Null 表示空值的特殊形態 注意!! null 與 Null、NULL 或任何其他變體不同

undefined 值未被宣告

Number 數字 int整數 float小數

String 字串

Object 物件

### 字串轉數值

parseInt() 只會返回整數，因此減少了對小數的使用

## 正規表達式

正規表達式是被用來匹配字串中字元組合的模式。

在 JavaScript 中，正規表達式也是物件，這些模式在 RegExp 的 exec (en-US) 和 test (en-US) 方法中，以及 String 的 match、replace、search、split 等方法中被運用

## 字串字面值

字串字面值是用雙引號（“）或單引號（'）包住的零或多個字元。字串必須用同類的引號定界；也就是「兩個單引號」或「兩個雙引號」

可以在字串字面值上調用 String 物件的任何方法 - JavaScript 將自動轉換字串字面值為臨時 String 物件並調用該方法，然後丟棄該臨時 String 物件。





