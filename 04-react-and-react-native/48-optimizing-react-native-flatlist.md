# 48. How do you optimize a long `FlatList` in React Native?

## Overview

A long `FlatList` can drop frames (blank areas while scrolling, janky UI thread) if items re-render unnecessarily or layout measurements are expensive.

---

## Key `FlatList` Optimizations

1. **Memoize Row Items (`React.memo`)** and stabilize `renderItem` & `keyExtractor` with `useCallback`.
2. **Provide `getItemLayout` for Fixed-Height Rows**: Lets `FlatList` skip async dynamic height measurements (`O(1)` scroll-to-index).
3. **Tune Windowing Props**:
   - `initialNumToRender`: Render just enough items to fill the initial screen (e.g., `10`).
   - `maxToRenderPerBatch`: Number of items rendered per scroll batch (e.g., `10`).
   - `windowSize`: Multiplier of visible viewport height kept mounted (default `21`; lowering to `5`–`11` saves RAM).
   - `removeClippedSubviews={true}`: Detaches off-screen native views (especially helpful on Android).
4. **Avoid Inline Anonymous Functions/Styles** inside `renderItem`.
5. **Consider `FlashList` (by Shopify)**: Drop-in replacement that recycles views like native `RecyclerView`/`UICollectionView` for 5–10x better FPS on massive lists.

---

## Code Example

```tsx
import React, { useCallback } from "react";
import { FlatList, StyleSheet, Text, View } from "react-native";

const ITEM_HEIGHT = 72;

const RowItem = React.memo(({ item }: { item: { id: string; title: string } }) => (
  <View style={styles.row}>
    <Text style={styles.title}>{item.title}</Text>
  </View>
));

export function OptimizedFeed({ data }: { data: { id: string; title: string }[] }) {
  const renderItem = useCallback(
    ({ item }: { item: { id: string; title: string } }) => <RowItem item={item} />,
    []
  );

  const keyExtractor = useCallback((item: { id: string }) => item.id, []);

  // Eliminates dynamic measurement overhead for fixed-height items
  const getItemLayout = useCallback(
    (_: unknown, index: number) => ({
      length: ITEM_HEIGHT,
      offset: ITEM_HEIGHT * index,
      index,
    }),
    []
  );

  return (
    <FlatList
      data={data}
      renderItem={renderItem}
      keyExtractor={keyExtractor}
      getItemLayout={getItemLayout}
      initialNumToRender={10}
      maxToRenderPerBatch={10}
      windowSize={7}
      removeClippedSubviews
    />
  );
}

const styles = StyleSheet.create({
  row: { height: ITEM_HEIGHT, justifyContent: "center", paddingHorizontal: 16 },
  title: { fontSize: 16 },
});
```
