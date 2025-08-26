# Capacitor Cafebazaar In-App Billing Plugin

یک پلاگین Capacitor برای پیاده‌سازی پرداخت درون‌برنامه‌ای کافه‌بازار با استفاده از کتابخانه Poolakey.

[![npm version](https://badge.fury.io/js/%40salarizadi%2Fcapacitor-cafebazaar-poolakey.svg)](https://badge.fury.io/js/%40salarizadi%2Fcapacitor-cafebazaar-poolakey)

## نصب

```bash
npm install @salarizadi/capacitor-cafebazaar-poolakey
npx cap sync
```

## پیکربندی

### Android

نیازی به پیکربندی خاصی نیست. پلاگین به صورت خودکار تنظیمات لازم را اضافه می‌کند.

## استفاده

### 1. راه‌اندازی اولیه
برای استفاده از پلاگین، ابتدا باید آن را مقداردهی اولیه کنید:

```javascript
import { CafebazaarPoolakey } from '@salarizadi/capacitor-cafebazaar-poolakey';

// یا
// const { CafebazaarPoolakey } = window.Capacitor.Plugins;


// اتصال به سرویس کافه‌بازار
await CafebazaarPoolakey.initialize({
    rsaPublicKey: 'YOUR_RSA_PUBLIC_KEY' // از پنل کافه‌بازار
});
```

### 2. دریافت لیست محصولات
برای دریافت اطلاعات محصولات، باید SKU آنها را داشته باشید:

```javascript
const result = await CafebazaarPoolakey.getProducts({
    skus: ['premium_1', 'coins_100', 'remove_ads']
});

console.log('Products:', result.products);
// نمونه خروجی:
// [
//    {
//       sku: "coins_100",
//       title: "بسته ۱۰۰ سکه",
//       price: "۱۵,۰۰۰ تومان",
//       description: "یک بسته شامل ۱۰۰ سکه طلایی"
//    }
// ]

console.log('State', result.state); // QUERY_SUCCEEDED
```

### 3. خرید محصول
برای شروع فرآیند خرید:

```javascript
try {
    const purchaseResult = await CafebazaarPoolakey.purchaseProduct({
        productId: 'coins_100',
        payload: 'Optional developer payload'
    });

    if (purchaseResult.state === 'PURCHASED') {
        // خرید موفق
        console.log('Purchase info:', purchaseResult.purchase);
        
        // تایید با سرور شما
        const verificationResult = await verifyPurchaseWithServer({
            orderId: purchaseResult.purchase.orderId,
            purchaseToken: purchaseResult.purchase.purchaseToken
        });
        
        if (verificationResult.success) {
            // اضافه کردن آیتم به حساب کاربر
            await addItemToUserAccount();
            
            // اعلام مصرف به کافه‌بازار
            await CafebazaarPoolakey.consumeProduct({
                token: purchaseResult.purchase.purchaseToken
            });
        }
    }
} catch (error) {
    console.error('Purchase failed:', error);
}
```

### 4. بررسی خریدهای قبلی
برای دریافت لیست خریدهای کاربر:

```typescript
const purchaseInfo = await CafebazaarPoolakey.getPurchaseInfo();
console.log('Previous purchases:', purchaseInfo.purchases);
```

### 5. بررسی وضعیت اتصال
برای اطمینان از اتصال به سرویس کافه‌بازار:

```typescript
const connectionState = await CafebazaarPoolakey.getConnectionState();
console.log('Connection state:', connectionState.state);
```

## نمونه کامل پیاده‌سازی

```javascript
class InAppPurchaseService {
    private async initializePayment() {
        try {
            const result = await CafebazaarPoolakey.initialize({
                rsaPublicKey: 'YOUR_RSA_PUBLIC_KEY'
            });
            return result.connected;
        } catch (error) {
            console.error('Failed to initialize payment:', error);
            return false;
        }
    }

    async purchaseCoinPack() {
        try {
            // 1. اتصال به سرویس
            const isConnected = await this.initializePayment();
            if (!isConnected) {
                throw new Error('Could not connect to Bazaar service');
            }

            // 2. شروع فرآیند خرید
            const purchaseResult = await CafebazaarPoolakey.purchaseProduct({
                productId: 'coin_pack_100'
            });

            if (purchaseResult.state === 'PURCHASED') {
                // 3. تایید خرید با سرور
                const verificationResult = await this.verifyPurchase({
                    orderId: purchaseResult.purchase.orderId,
                    purchaseToken: purchaseResult.purchase.purchaseToken,
                    productId: purchaseResult.purchase.productId
                });

                if (verificationResult.success) {
                    // 4. اضافه کردن سکه به حساب کاربر
                    await this.addCoinsToUser(100);

                    // 5. اعلام مصرف به کافه‌بازار
                    await CafebazaarPoolakey.consumeProduct({
                        token: purchaseResult.purchase.purchaseToken
                    });

                    return {
                        success: true,
                        message: '۱۰۰ سکه به حساب شما اضافه شد'
                    };
                }
            }
        } catch (error) {
            console.error('Purchase error:', error);
            throw new Error('خطا در فرآیند خرید');
        }
    }

    private async verifyPurchase(purchaseData: {
        orderId: string;
        purchaseToken: string;
        productId: string;
    }) {
        // ارسال به سرور شما برای تایید
        const response = await fetch('YOUR_SERVER/verify-purchase', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(purchaseData)
        });
        return await response.json();
    }

    private async addCoinsToUser(amount: number) {
        // اضافه کردن سکه در سرور شما
        await fetch('YOUR_SERVER/add-coins', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ amount })
        });
    }
}
```

## نکات مهم

1. **مصرف محصول (Consume):**
   - فقط برای محصولات مصرف‌شدنی (مثل سکه، الماس) نیاز است
   - بعد از تایید خرید و اضافه کردن آیتم به حساب کاربر انجام می‌شود
   - به کافه‌بازار اعلام می‌کند که محصول تحویل داده شده و کاربر می‌تواند دوباره خرید کند

2. **امنیت:**
   - حتماً خریدها را با سرور خود تایید کنید
   - از `rsaPublicKey` برای تایید امضای خرید استفاده کنید
   - اطلاعات حساس را در سرور نگهداری کنید

3. **مدیریت خطاها:**
   - همیشه خطاهای احتمالی را مدیریت کنید
   - وضعیت اتصال را قبل از عملیات خرید بررسی کنید
   - از سیستم retry برای عملیات‌های مهم استفاده کنید

## API Reference

### Initialize
```typescript
initialize(options: { rsaPublicKey?: string }): Promise<{
    connected: boolean;
    state: ConnectionState;
}>;
```

### Get Products
```typescript
getProducts(options: {
    skus: string[];
}): Promise<{
    state: 'QUERY_SUCCEEDED';
    products: ProductDetails[];
}>;
```

### Purchase Product
```typescript
purchaseProduct(options: {
    productId: string;
    payload?: string;
    dynamicPriceToken?: string;
}): Promise<{
    state: PurchaseState;
    purchase?: PurchaseInfo;
}>;
```

### Consume Product
```typescript
consumeProduct(options: {
    token: string;
}): Promise<{
    state: 'CONSUMED';
    consumed: boolean;
}>;
```

### Get Purchase Info
```typescript
getPurchaseInfo(): Promise<{
    state: 'QUERY_SUCCEEDED';
    purchases: PurchaseInfo[];
}>;
```

## پشتیبانی پلتفرم

- ✅ Android
- ❌ iOS
- ❌ Web

## مجوز

MIT License

## سپاسگزاری
این پلاگین با استفاده از کتابخانه [Poolakey](https://github.com/cafebazaar/Poolakey) کافه‌بازار ساخته شده است.