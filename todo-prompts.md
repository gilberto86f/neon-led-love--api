👨‍💻

Add the images of the products that belong to a category

Request URL: http://localhost:3000/api/categories?page=1&perPage=12
Request method: GET

The idea is to show the list of categories and to be able to show the thumbnail preview of some images of the products of that category.

Currently the response looks something like this:

```
{
    "success": 1,
    "status": 200,
    "results": [
        {
            "id": 1,
            "name": "Video Juegos",
            "images": [],
            "slug": "video-juegos",
            "description": "Todo sobre el mundo de los video juegos!",
            "tags": [],
            "isActive": true,
            "notes": "Aquí hay que agregar todo lo relacionado a vide juegos, incluyendo Animes que tengan videojuegos",
            "createdAt": "2026-05-06T17:29:23.707Z",
            "updatedAt": "2026-07-03T23:10:45.326Z",
            "tagIds": [],
            "productIds": [
                2,
                7,
                8,
                9,
                10,
                5,
                3
            ]
        }
    ],
    "total": 1,
    "page": 1,
    "perPage": 12
}
```

Add in `images` an array of image URLs, add a maximum number of 4 URLs. If the category does not have products, or the products do not have images, show an empty array (`"images": []`).
Do not add multiple image URLs of the same product; Eg: if a category only has two products and the first product has multiple images and the second product does not have any images, only provide one image of that first product.

🤖

All tests pass. Changes made:

src/services/category.service.ts — withProducts now selects each linked product's images; a new previewImages helper builds up to 4 URLs, one per product (that product's first image), skipping imageless products, and overrides the stale images: [] DB column in the response.
src/swagger.ts — documented the images field as a computed preview, and updated the list-categories description.
README.md — updated the Category fields table and added a "Category images preview" section explaining the rule.
No migration needed since Category.images already existed as a column — it's just no longer read from the DB for the response; it's computed from the linked products each time.
