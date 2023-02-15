## Omit
```ts
interface Order {
    orderId: string;
    articleId: string;
    description: string;
    // 1. additionalInfo: string;
}

// 2. Unsustainable
// interface PostOrder {
//     articleId: string;
//     description: string;
// }

type PostOrder = Omit<Order, 'orderId'>;

const postOrder = (order: PostOrder) => {}

postOrder({
  articleId: 'articleId',
  description: 'description'
})
```

## Partial

```ts
// Partial

const updateOrder = (partialOrder: PartialOrderButWithId) => {}

type PartialOrderButWithId = Partial<Order> & { orderId: string }

updateOrder({
    orderId: 'orderId',
    articleId: 'updatedArticleId',
    desscription: '' // <-- typo
})
```