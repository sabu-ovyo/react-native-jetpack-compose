# Composable Parameters vs Props

## 1. Goal

Understand how Compose function parameters work like React props—passing data down, providing defaults, and using callbacks for events—while learning Kotlin-specific patterns like named arguments and trailing lambdas.

## 2. Why This Matters for React Native Developers

Props are how components receive data in React Native. Compose parameters serve the same role but with Kotlin syntax: default values, named arguments, and no separate "props object" unless you choose to use a data class.

## 3. React Native Mental Model

```tsx
type ProductCardProps = {
  title: string;
  price: number;
  onSale?: boolean;
  onPress: () => void;
};

function ProductCard({ title, price, onSale = false, onPress }: ProductCardProps) {
  return (
    <Pressable onPress={onPress}>
      <Text>{title}</Text>
      <Text>${price.toFixed(2)}</Text>
      {onSale && <Text>SALE</Text>}
    </Pressable>
  );
}

// Usage
<ProductCard title="Widget" price={9.99} onSale onPress={() => {}} />
```

Props are typed, can have defaults, and callbacks communicate events upward.

## 4. Jetpack Compose Mental Model

```kotlin
@Composable
fun ProductCard(
    title: String,
    price: Double,
    onSale: Boolean = false,
    onClick: () -> Unit
) {
    Card(onClick = onClick) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(title, style = MaterialTheme.typography.titleMedium)
            Text("$${"%.2f".format(price)}")
            if (onSale) {
                Text("SALE", color = MaterialTheme.colorScheme.error)
            }
        }
    }
}

// Usage — named arguments, skip onSale (uses default)
ProductCard(title = "Widget", price = 9.99, onSale = true, onClick = { })
```

Parameters with defaults, named arguments at call site, and trailing lambda syntax for content slots.

## 5. React Native vs Jetpack Compose Comparison

| Concept | React Native Props | Compose Parameters |
|---|---|---|
| Type definition | TypeScript interface/type | Kotlin function signature |
| Default values | Destructuring defaults | Kotlin default parameters |
| Named passing | JSX attribute names | Kotlin named arguments |
| Children | `children` prop / JSX nesting | Trailing `@Composable () -> Unit` lambda |
| Event callbacks | `onPress`, `onChange` | `onClick`, `onValueChange` lambdas |
| Required vs optional | TypeScript `?` optional | Default value or nullable type |
| Spread props | `{...props}` | No direct equivalent—pass explicitly |

## 6. Code Practice Setup

- **File:** Replace entire `MainActivity.kt`.
- **Package:** `com.example.rncomposeworkbook`.
- **Action:** Paste Section 7, fix package/theme, click **Run**.

## 7. Copy-Paste Working Code

```kotlin
package com.example.rncomposeworkbook

import android.os.Bundle
import android.widget.Toast
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Scaffold
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.dp
import com.example.rncomposeworkbook.ui.theme.RNComposeWorkbookTheme

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent {
            RNComposeWorkbookTheme {
                Scaffold(modifier = Modifier.fillMaxSize()) { innerPadding ->
                    ParametersVsPropsDemo(
                        modifier = Modifier.padding(innerPadding)
                    )
                }
            }
        }
    }
}

@Composable
fun ProductCard(
    title: String,
    price: Double,
    onSale: Boolean = false,
    badge: String? = null,
    onClick: () -> Unit,
    modifier: Modifier = Modifier
) {
    Card(
        onClick = onClick,
        modifier = modifier.fillMaxWidth(),
        colors = CardDefaults.cardColors(
            containerColor = if (onSale) {
                MaterialTheme.colorScheme.errorContainer
            } else {
                MaterialTheme.colorScheme.surfaceVariant
            }
        )
    ) {
        Column(
            modifier = Modifier.padding(16.dp),
            verticalArrangement = Arrangement.spacedBy(4.dp)
        ) {
            Text(title, style = MaterialTheme.typography.titleMedium)
            Text(
                text = "$${"%.2f".format(price)}",
                style = MaterialTheme.typography.bodyLarge
            )
            if (onSale) {
                Text(
                    text = "SALE",
                    color = MaterialTheme.colorScheme.error,
                    style = MaterialTheme.typography.labelLarge
                )
            }
            badge?.let {
                Text(
                    text = it,
                    style = MaterialTheme.typography.labelSmall,
                    color = MaterialTheme.colorScheme.primary
                )
            }
        }
    }
}

@Composable
fun ParametersVsPropsDemo(modifier: Modifier = Modifier) {
    val context = LocalContext.current

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        verticalArrangement = Arrangement.spacedBy(12.dp)
    ) {
        Text(
            text = "Parameters vs Props",
            style = MaterialTheme.typography.headlineSmall
        )
        Text(
            text = "Tap a card. Parameters with defaults work like optional props.",
            style = MaterialTheme.typography.bodyMedium
        )
        ProductCard(
            title = "Widget Pro",
            price = 29.99,
            onSale = true,
            badge = "Best Seller",
            onClick = {
                Toast.makeText(context, "Widget Pro tapped", Toast.LENGTH_SHORT).show()
            }
        )
        ProductCard(
            title = "Basic Gadget",
            price = 9.99,
            onClick = {
                Toast.makeText(context, "Basic Gadget tapped", Toast.LENGTH_SHORT).show()
            }
        )
        ProductCard(
            title = "Premium Kit",
            price = 49.99,
            onSale = true,
            onClick = {
                Toast.makeText(context, "Premium Kit tapped", Toast.LENGTH_SHORT).show()
            }
        )
    }
}

@Preview(showBackground = true)
@Composable
private fun ParametersVsPropsDemoPreview() {
    RNComposeWorkbookTheme {
        ParametersVsPropsDemo()
    }
}
```

## 8. How to Run

1. Replace `MainActivity.kt` with the code above.
2. Fix package and theme import.
3. Run on emulator or device.

## 9. Expected Output

Three product cards stacked vertically. Sale items have a reddish background and "SALE" label. The first card also shows a "Best Seller" badge. Tapping any card shows a Toast with the product name.

## 10. Practice Task

Add a `discountPercent: Int? = null` parameter. When provided, show `"Save X%"` below the price. Pass it to one card and leave it null on others to test the default.

## 11. Practice Area

### My Practiced Code

```kotlin
// Paste your modified code here.
```

### What I Changed

- 

## 12. Screenshot Proof

Screenshot showing all three product cards with different parameter combinations.

Suggested filename: `03-08-composable-parameters-vs-props.png`

## 13. Common Mistakes

- **Putting `modifier` first in signature:** Convention is `modifier: Modifier = Modifier` as the last parameter before trailing lambdas.
- **Forgetting named arguments:** Without them, it's easy to swap parameter order silently.
- **Using nullable instead of default:** `onSale: Boolean = false` is cleaner than `onSale: Boolean?`.
- **Not hoisting state:** Parameters should receive values and callbacks, not manage their own mutable state (covered in state hoisting lesson).

## 14. Summary

Compose parameters are props in Kotlin form: typed, with defaults, passed by name, and callbacks for events. The `modifier` parameter follows a convention of being last. Mastering parameter patterns lets you build reusable composables just like React components.
