---
description: What one TikTok Shop listing looks like to a buyer, who sells it, and how it sits in its category
---

Audit a single TikTok Shop product and tell me what a buyer in the US sees.

Ask me for the product URL or the product id if I have not given one.

Then:

1. Call `hasdata_tiktok_shop_product_getTikTokShopProduct` with the `url` or the `productId`. If the response carries an `error` string and no `product`, tell me the product is not available on TikTok Shop US and stop.
2. Report title, price, rating, `reviewsCount`, the share of five-star ratings from `ratingBreakdown`, `soldCount`, badges, the shipping fee and the delivery window.
3. List the variants from `skus` with the options, price and stock of each. Name the cheapest one. If `price` is a range, give the low end from `extractedPrice` and the high end from `extractedMaxPrice`.
4. Report the store's rating, followers, units sold and product count from `shop` in the same response. Then call `hasdata_tiktok_shop_store_getTikTokShopStore` with `shop.id` as `sellerId` and say where this product sits on the first page of the store's listings by `soldCount`.
5. Take the `id` of the entry with the highest `level` in `product.categories` and call `hasdata_tiktok_shop_category_getTikTokShopCategory` with it as `categoryId`. Compare this product's price, rating and `soldCount` with the products on that page, and say that one page is only a sample of the category.
6. Close with the gap between what the listing promises and what the reviews in the product response, the seller's record and the category neighbours say about it.

That is three calls and 30 credits. Do not page the store or the category unless I ask, because each page is another call.

If a field is missing from the payload, say the listing does not carry it rather than inventing one.
