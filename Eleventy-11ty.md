

## 概覽
方便好用的 Static Site generator

eleventy 基本上採用 nunjucks 還有 markdown 作為 template engine，也可以自己改成其他像是 ejs 之類的東西

## 檔案結構

_data: 在這裡面產生的資料可以透過 `{{ [filename].[props] }}` 來使用



posts: 文章的實際內容（.md）放在這裡面

404.md: 404 的錯誤頁面

.eleventy.js：整個專案 compile 的程序可以從這邊控制

## nunjucks

使用變數

```
{{ [varname].[props] }}
```
```
{{ username }}
{{ foo.bar }}
{{ foo["bar"] }}
```

#### filter


for loop

{%- for entry in collections.all | eleventyNavigation %}
          <li class="nav-item{% if entry.url == page.url %} nav-item-active{% endif %}">
            <a href="{{ entry.url | url }}">{{ entry.title }}</a>
          </li>
        {%- endfor %}


#### Comment
```
{# <share-widget>
</share-widget> #}
```

