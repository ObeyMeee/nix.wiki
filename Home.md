# Челночная сортировка (Shuttle Sort)
## Действие алгоритма
### Данная сортировка является некой комбинацией пузырьковой сортировкой и сортировкой вставками. Суть алгоритма в том, что мы итерируем слева направо, при этом при выполнении swap элементов мы выполняем проверку всех остальных элементов, которые остались позади, не нужно ли повторить swap.

## Сложность алгоритма
### Сложность также, как и в пузырьковой сортировкой, остается квадратичной - _O(n^2)_, но количество итераций уменьшается

## Реализация алгоритма
### Сортировка
```
int[] array = {10, 2, 10, 3, 1, 2, 5};
System.out.println(Arrays.toString(array));
for (int i = 1; i < array.length; i++) {
	if (array[i] < array[i - 1]) {
		swap(array, i, i - 1);
		for (int z = i - 1; (z - 1) >= 0; z--) {
			if (array[z] < array[z - 1]) {
				swap(array, z, z - 1);
			} else {
				break;
			}
		}
	}
}
System.out.println(Arrays.toString(array));
```

Метод swap
```
private static void swap(int[] array, int z, int i) {
     int temp = array[z];
     array[z] = array[i];
     array[i] = temp;
}
```
