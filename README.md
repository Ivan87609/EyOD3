# EyOD3
package Ordenamiento;

import java.util.Random;
public class LinearSearchTest {
       
      

    public static void main(String[] args) {
        int size = 1_000_000;
        int[] data = new int[size];
        Random random = new Random();

        for (int i = 0; i < size; i++) {
            data[i] = random.nextInt(1_000_000);
        }

        int target = data[random.nextInt(size)];

        long start = System.currentTimeMillis();
        int index = linearSearch(data, target);
        long end = System.currentTimeMillis();

        System.out.println("Target encontrado en posición: " + index);
        System.out.println("Búsqueda lineal terminó en: " + (end - start) + " ms");
    }
    public static int linearSearch(int[] array, int target) {
        for (int i = 0; i < array.length; i++) {
            if (array[i] == target) {
                return i;
            }
        }
        return -1;
    }
}
