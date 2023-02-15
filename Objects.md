# Flexible object declarations
```ts
interface Article {
    articleId: string;
    name: string;
    partNumbers: string[];
}

// Object declarations are nice and readable, no builders or other silly stuff
const article1 : Article = {
    articleId: 'articleId',
    name: 'articleName',
    partNumbers: ['part1', 'part2']
}

const processArticle = (article: Article) => {
    console.log(article.articleId);
}

processArticle(article1);

const impliedArticle = {
    aarticleId: 'articleId', // <-- typo
    name: 'articleName',
    partNumbers: [12, 13] // <-- wrong type
}

processArticle(impliedArticle);

// Inline is fine as well
processArticle({
    articleId: 'articleId',
    name: 'theName',
    partNumbers: []
})
```