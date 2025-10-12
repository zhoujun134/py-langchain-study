以下是一个**高效、简洁**的 Java 快速排序实现，适用于泛型数组（支持任意实现了 `Comparable` 接口的类型），并采用**双路快排**优化重复元素场景：

---

### ✅ Java 快速排序（泛型 + 双路优化）

```java
import java.util.Arrays;

public class QuickSort {

    /**
     * 对数组进行快速排序（原地排序）
     */
    public static <T extends Comparable<? super T>> void sort(T[] arr) {
        if (arr == null || arr.length < 2) return;
        quickSort(arr, 0, arr.length - 1);
    }

    private static <T extends Comparable<? super T>> void quickSort(T[] arr, int left, int right) {
        if (left >= right) return;

        // 分区操作
        int pivotIndex = partition(arr, left, right);

        // 递归排序左右子数组
        quickSort(arr, left, pivotIndex - 1);
        quickSort(arr, pivotIndex + 1, right);
    }

    /**
     * 双路分区（处理重复元素更高效）
     */
    private static <T extends Comparable<? super T>> int partition(T[] arr, int left, int right) {
        // 随机选择基准，避免最坏情况
        swap(arr, left, left + (int) (Math.random() * (right - left + 1)));
        T pivot = arr[left];

        int i = left + 1, j = right;
        while (true) {
            while (i <= j && arr[i].compareTo(pivot) < 0) i++;
            while (i <= j && arr[j].compareTo(pivot) > 0) j--;
            if (i >= j) break;
            swap(arr, i++, j--);
        }
        swap(arr, left, j); // 将基准放到正确位置
        return j;
    }

    private static void swap(Object[] arr, int i, int j) {
        Object tmp = arr[i];
        arr[i] = arr[j];
        arr[j] = tmp;
    }

    // 测试
    public static void main(String[] args) {
        Integer[] nums = {5, 2, 9, 1, 5, 6, 7};
        QuickSort.sort(nums);
        System.out.println(Arrays.toString(nums)); // 输出: [1, 2, 5, 5, 6, 7, 9]
    }
}
```

---

### 🔍 特点说明
| 特性         | 说明 |
|--------------|------|
| **泛型支持** | 支持任意 `Comparable` 类型（如 `Integer`, `String`, 自定义类） |
| **双路分区** | 避免大量重复元素导致的性能退化 |
| **随机基准** | 降低最坏情况概率（如已排序数组） |
| **原地排序** | 空间复杂度 `O(log n)`（递归栈） |

---

如需对 `int[]` 等基本类型数组排序，可替换为专用版本（避免装箱开销）。需要我提供吗？