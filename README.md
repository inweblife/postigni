# Постигни победа

Статичен сайт (HTML, CSS, JS) за https://postigni.win — деплой през Netlify.

## Чеклист за нова статия

1. Файл `blog/SLUG/index.html`.
2. JSON-LD блок в `<head>`, точно преди `</head>`:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BlogPosting",
  "headline": "H1 НА СТАТИЯТА",
  "image": "https://postigni.win/img/IMAGE.webp",
  "datePublished": "YYYY-MM-DD",
  "dateModified": "YYYY-MM-DD",
  "author": {
    "@type": "Organization",
    "name": "Постигни победа",
    "url": "https://postigni.win/"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Постигни победа",
    "url": "https://postigni.win/"
  },
  "mainEntityOfPage": "https://postigni.win/blog/SLUG/"
}
</script>
```

   Кавичките в `headline` се пишат `\"`.
3. Ред в `sitemap-static.xml` с `lastmod` = `dateModified`.
4. Запис в `feed.xml` с `pubDate` = `datePublished`.
5. При редакция на статията: нова дата в `dateModified` и в `lastmod`.
