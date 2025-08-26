# Capacitor Cafebazaar In-App Billing Plugin Documentation

[![npm version](https://badge.fury.io/js/%40salarizadi%2Fcapacitor-cafebazaar-poolakey.svg)](https://www.npmjs.com/package/@salarizadi/capacitor-cafebazaar-poolakey)
![Downloads](https://img.shields.io/npm/dt/@salarizadi/capacitor-cafebazaar-poolakey)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A Capacitor plugin for implementing Cafebazaar in-app billing using the Poolakey library.

## Installation

```bash
npm install @salarizadi/capacitor-cafebazaar-poolakey
npx cap sync
```

## Configuration

### Android

No additional configuration is needed. The plugin automatically adds the necessary settings.

## Usage

### 1. Initialization
Initialize the plugin before using it:

```typescript
import { CafebazaarPoolakey } from '@salarizadi/capacitor-cafebazaar-poolakey';

// OR
// const { CafebazaarPoolakey } = window.Capacitor.Plugins;

// Connect to Cafebazaar service
await CafebazaarPoolakey.initialize({
    rsaPublicKey: 'YOUR_RSA_PUBLIC_KEY' // from Cafebazaar panel
});
```

### 2. Get Products List
To get product information, you need their SKUs:

```typescript
const result = await CafebazaarPoolakey.getProducts({
    skus: ['premium_1', 'coins_100', 'remove_ads']
});

console.log('Products:', result.products);
// Sample output:
// [
//    {
//       sku: "coins_100",
//       title: "100 Coins Pack",
//       price: "15,000 Tomans",
//       description: "A pack of 100 gold coins"
//    }
// ]

console.log('State:', result.state); // QUERY_SUCCEEDED
```

### 3. Purchase Product
To start the purchase process:

```typescript
// Listen to purchase state changes
CafebazaarPoolakey.addListener('purchaseStateChanged', (state) => {
    console.log('Purchase state:', state);
    // state.state can be: 'PURCHASE_BEGAN', 'PURCHASED', 'CANCELLED', 'FAILED'
});

try {
    const purchaseResult = await CafebazaarPoolakey.purchaseProduct({
        productId: 'coins_100',
        payload: 'Optional developer payload'
    });

    if (purchaseResult.state === 'PURCHASED') {
        // Purchase successful
        console.log('Purchase info:', purchaseResult.purchase);
        
        // Verify with your server
        const verificationResult = await verifyPurchaseWithServer({
            orderId: purchaseResult.purchase.orderId,
            purchaseToken: purchaseResult.purchase.purchaseToken
        });
        
        if (verificationResult.success) {
            // Add item to user account
            await addItemToUserAccount();
            
            // Consume the purchase
            await CafebazaarPoolakey.consumeProduct({
                token: purchaseResult.purchase.purchaseToken
            });
        }
    }
} catch (error) {
    console.error('Purchase failed:', error);
}
```

### 4. Check Previous Purchases
To get user's purchase history:

```typescript
const purchaseInfo = await CafebazaarPoolakey.getPurchaseInfo();
console.log('Previous purchases:', purchaseInfo.purchases);
```

### 5. Check Connection State
To ensure connection to Cafebazaar service:

```typescript
const connectionState = await CafebazaarPoolakey.getConnectionState();
console.log('Connection state:', connectionState.state);
```

## Complete Implementation Example

```typescript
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
            // 1. Connect to service
            const isConnected = await this.initializePayment();
            if (!isConnected) {
                throw new Error('Could not connect to Bazaar service');
            }

            // 2. Listen to purchase states
            CafebazaarPoolakey.addListener('purchaseStateChanged', (state) => {
                console.log('Purchase state changed:', state);
            });

            // 3. Start purchase process
            const purchaseResult = await CafebazaarPoolakey.purchaseProduct({
                productId: 'coin_pack_100'
            });

            if (purchaseResult.state === 'PURCHASED') {
                // 4. Verify purchase with server
                const verificationResult = await this.verifyPurchase({
                    orderId: purchaseResult.purchase.orderId,
                    purchaseToken: purchaseResult.purchase.purchaseToken,
                    productId: purchaseResult.purchase.productId
                });

                if (verificationResult.success) {
                    // 5. Add coins to user account
                    await this.addCoinsToUser(100);

                    // 6. Consume the purchase in Cafebazaar
                    await CafebazaarPoolakey.consumeProduct({
                        token: purchaseResult.purchase.purchaseToken
                    });

                    return {
                        success: true,
                        message: '100 coins added to your account'
                    };
                }
            }
        } catch (error) {
            console.error('Purchase error:', error);
            throw new Error('Error in purchase process');
        }
    }

    private async verifyPurchase(purchaseData: {
        orderId: string;
        purchaseToken: string;
        productId: string;
    }) {
        // Send to your server for verification
        const response = await fetch('YOUR_SERVER/verify-purchase', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(purchaseData)
        });
        return await response.json();
    }

    private async addCoinsToUser(amount: number) {
        // Add coins in your server
        await fetch('YOUR_SERVER/add-coins', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ amount })
        });
    }
}
```

## Important Notes

1. **Purchase States:**
   - `PURCHASE_BEGAN`: Purchase flow has started
   - `PURCHASED`: Purchase completed successfully
   - `CANCELLED`: User cancelled the purchase
   - `FAILED`: Purchase failed with error

2. **Product Consumption:**
   - Only required for consumable products (like coins, gems)
   - Should be done after purchase verification and item delivery
   - Tells Cafebazaar that the item has been delivered and can be purchased again

3. **Security:**
   - Always verify purchases with your server
   - Use `rsaPublicKey` for purchase signature verification
   - Keep sensitive information on your server

4. **Error Handling:**
   - Always handle potential errors
   - Check connection status before purchase operations
   - Implement retry system for important operations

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

## Platform Support

- ✅ Android
- ❌ iOS
- ❌ Web

## License

MIT License © 2025 [Salar Izadi](https://github.com/salarizadi)

## Acknowledgments
This plugin is built using Cafebazaar's [Poolakey](https://github.com/cafebazaar/Poolakey) library.