# What is it?
**Exponential search** (also called **doubling search** or **galloping search** or **Struzik search**) is an algorithm, created by Jon Bentley in 1976, for searching sorted, unbounded/infinite lists. There are numerous ways to implement this with the most common being to determine a range that the search key resides in and performing a binary search within that range. This takes O(log i) where i is the position of the search key in the list, if the search key is in the list, or the position where the search key should be, if the search key is not in the list.[[1]](https://en.wikipedia.org/wiki/Exponential_search)

# How it works
Exponential Search has two phases.

The first phase finds the portion of `x` that contains `z` if it’s present in the array. More specifically, the first phase finds the number `j` such that `x[2^j] \leq z  < x[2^{j+1}]`.

The idea is to partition `x` into sub-arrays of incremental sizes and check them consecutively until we find the one that can contain `z`. The boundary indices of those sub-arrays are powers of `2`, hence the algorithm’s name.

In the second phase, the algorithm looks for `z` in `{x[2^j:(2^{j+1}-1)]=[x[2^j], x[2^j+1],  x[2^j+2], ... , x[2^{j+1} - 1]]}` using Binary Search.
[[2]](https://www.baeldung.com/cs/exponential-search)

# Using Java

```
class Main {
    private static int binarySearch(int[] A, int left, int right, int x) {
        if (left > right) {
            return -1;
        }
 
        int mid = (left + right) / 2;

        if (x == A[mid]) {
            return mid;
        }
 
        else if (x < A[mid]) {
            return binarySearch(A, left, mid - 1, x);
        }
 
        else {
            return binarySearch(A, mid + 1, right, x);
        }
    }
 
    public static int exponentialSearch(int[] A, int x) {
        if (A == null || A.length == 0) {
            return -1;
        }
 
        int bound = 1;
 
        while (bound < A.length && A[bound] < x) {
            bound *= 2;      
        }
 
        return binarySearch(A, bound/2, Integer.min(bound, A.length - 1), x);
    }

    public static void main(String[] args){
        int[] A = {2, 5, 6, 8, 9, 10};
        int key = 9;
 
        int index = exponentialSearch(A, key);
 
        if (index != -1) {
            System.out.println("Element found at index " + index);
        }
        else {
            System.out.println("Element not found in the array");
        }
    }
}
```
[[3]](https://www.techiedelight.com/ru/exponential-search/#:~:text=%D0%AD%D0%BA%D1%81%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%BE%D0%B8%D1%81%D0%BA%20%E2%80%94%20%D1%8D%D1%82%D0%BE%20%D0%B0%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC%2C%20%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D1%83%D0%B5%D0%BC%D1%8B%D0%B9,%D0%BF%D0%BE%D0%B8%D1%81%D0%BA%20%D0%B2%20%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%D0%B0%D1%85%20%D1%8D%D1%82%D0%BE%D0%B3%D0%BE%20%D0%B4%D0%B8%D0%B0%D0%BF%D0%B0%D0%B7%D0%BE%D0%BD%D0%B0.)

# Performance
The first stage of the algorithm takes `O(log i)` time, where `i` is the index where the search key would be in the list. This is because, in determining the upper bound for the binary search, the while loop is executed exactly `log(i)`  times. Since the list is sorted, after doubling the search index `log(i)`  times, the algorithm will be at a search index that is greater than or equal to `i` as `2^log(i)>= i`. As such, the first stage of the algorithm takes `O(log i)` time.

The second part of the algorithm also takes `O(log i)` time. As the second stage is simply a binary search, it takes `O(log n)` where n is the size of the interval being searched. The size of this interval would be `2j - 2j - 1` where, as seen above, `j = log i`. This means that the size of the interval being searched is `2log i - 2log i - 1 = 2log i - 1`. This gives us a run time of `log (2log i - 1) = log (i) - 1 = O(log i)`.

This gives the algorithm a total runtime, calculated by summing the runtimes of the two stages, of `O(log i) + O(log i) = 2 O(log i) = O(log i)`.

[[1]](https://en.wikipedia.org/wiki/Exponential_search)

# References

[1 en.wikipedia.org](https://en.wikipedia.org/wiki/Exponential_search)

[2 baeldung.com](https://www.baeldung.com/cs/exponential-search)

[3 techiedelight.com](https://www.techiedelight.com/ru/exponential-search/#:~:text=%D0%AD%D0%BA%D1%81%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%BE%D0%B8%D1%81%D0%BA%20%E2%80%94%20%D1%8D%D1%82%D0%BE%20%D0%B0%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC%2C%20%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D1%83%D0%B5%D0%BC%D1%8B%D0%B9,%D0%BF%D0%BE%D0%B8%D1%81%D0%BA%20%D0%B2%20%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%D0%B0%D1%85%20%D1%8D%D1%82%D0%BE%D0%B3%D0%BE%20%D0%B4%D0%B8%D0%B0%D0%BF%D0%B0%D0%B7%D0%BE%D0%BD%D0%B0.)