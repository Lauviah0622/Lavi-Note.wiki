
client State => none persistant, 同步的, Client owned

server State => persesited remotely，非同步的， => 依賴每次 asnyc data 的 snapshot 
server State 需要面對的問題：
- cache，
- deduping request，這個跟 cache 基本上差不多意思一體兩面，就是減少多餘的 Request
- background update
- outdated Request  ？？
- pagination / incremental 分頁，這個場景蠻具體的
- mutation (?) 看起來像是操作資料？現在聽起來我覺得應該是指 post 那種的，操作 server 資料的 api 嗎？
- 垃圾回收機制

React-query 專門處理 server State 的東西

## 使用

下載，然後這種東西通常都要在外面包一個 provider，React-Query 也不例外。等等，那 React-query 的 Global State 是什麼？？？ 喔喔喔！拿來儲存 api 的 cache，所以 cache 是全域的，而且我們需要設定 key 來確定你要用哪個 cache。


## `useQeury`




### select 
很有可能一個 API 被不同的 component 呼叫，雖然 fetch 的是同樣的 API 資料，但是他們需要轉化成自己 component 需要的資料，這時候就需要 Select。

### keepValueExist
在 API fetch 的時候不會清空 query state 的內容
