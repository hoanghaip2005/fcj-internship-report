---
title: "5.3.1 Amazon DynamoDB"
weight: 1
draft: false
---

## Create five tables and seed test data

1. DynamoDB → Tables → Create table; on-demand, default encryption, String keys.
2. Create Products (`flashrush-manual-products`, partition key `productId`), Orders (`flashrush-manual-orders`, `orderId`), Campaigns (`flashrush-manual-campaigns`, `campaignId`); these three have no sort key.
3. Create Customers and Business using the schema below, then wait for all five tables ACTIVE. Customers requires the recordId sort key. No GSI/TTL is required here.
4. Products → Explore table items → Create item → JSON view. Create fixture productId=manual-sku-001; name, description, category; price=199000, originalPrice=299000, stock=10, initialStock=10 (Number), images=["/images/headphones.jpg"], colors=[], isFlashSale=true. Verify the image exists in frontend/public/images. saleStartsAt/saleEndsAt must be ISO-8601 UTC values covering the session.
5. Campaigns → Create item: campaignId=manual-demo, name=Console demo, current startTime/endTime, productIds=["manual-sku-001"], maxQtyPerOrder=1 (Number). Include each fixture in an active campaign.
6. Do not seed Orders; the API creates IDs, idempotency and enqueue state. Record stock before/after testing; one CONFIRMED order does not demonstrate overselling protection.

## Customer schema and data

Console → DynamoDB → Create table, on-demand and encryption, then wait ACTIVE. In addition to Products/Orders/Campaigns create:

| Manual table | Partition key | Sort key |
|---|---|---|
| flashrush-manual-customers | userId (String) | recordId (String) |
| flashrush-manual-business | id (String) | none |

Do not forge customer records to bypass Cognito or store passwords/tokens. API writes authenticated profile/cart/history/wallet data. Business contains vouchers, redemptions and movements; never edit usedCount/stock manually while orders are pending. Seed vouchers only through approved admin operations. Capture ACTIVE/key schemas without personal records.

### Cognito mapping

Customers.userId is the verified Cognito sub, not email. Removing a Cognito user does not automatically delete Customers/Business records.

## Reference Console screenshots

Historical images illustrate Console locations only. Fewer-table/variable/route settings in images are not the target; follow the full instructions above. Images do not establish manual acceptance.

![Historical Console evidence 1](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-01.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 2](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-02.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 3](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-03.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 4](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-04.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 5](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-05.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 6](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-06.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 7](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-07.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 8](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-08.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 9](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-09.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 10](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-10.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 11](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/update-003.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 12](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-11.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 13](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-12.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 14](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-13.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 15](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/image-14.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 16](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/update-004.png)

*Reference image; compare with the complete settings above.*

![Historical Console evidence 17](/images/5-Workshop/FLASHRUSH/evidence/5.3.1-DynamoDB/update-005.png)

*Reference image; compare with the complete settings above.*
