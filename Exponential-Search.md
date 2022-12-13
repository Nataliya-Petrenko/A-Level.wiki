# What is it?

**Exponential search** (also called **doubling search** or **galloping search** or **Struzik search**) is an algorithm, created by Jon Bentley in 1976, for searching sorted, unbounded/infinite lists. There are numerous ways to implement this with the most common being to determine a range that the search key resides in and performing a binary search within that range. [[1]](https://en.wikipedia.org/wiki/Exponential_search)

# Our goal: unbounded Search

In a classical search problem, our goal is to find the index of a value `z` in an n-element sorted array `x (x[i] <= x[i+1] for i=1,2, ..., n-1)`. 

However, there are cases when `n` is so large that `x` can’t fit into memory, or we have an infinite collection `[x_m] = {f(m)}` to search, so we’re solving an unbounded search problem.

We can’t use Binary Search since it assumes that its input is a finite array. One of the methods we can use is the Exponential Search algorithm. It assumes that we can evaluate (or find) `x_m` for any integer `m` in the search domain and that `x` is sorted. [[2]](https://www.baeldung.com/cs/exponential-search)

# How it works

Exponential Search has two phases.

The first phase finds the portion of `x` that contains `z` if it’s present in the array. The idea is to partition `x` into sub-arrays of incremental sizes and check them consecutively until we find the one that can contain `z`. The boundary indices of those sub-arrays are powers of `2`, hence the algorithm’s name.

![Unbounded search](https://user-images.githubusercontent.com/110383852/207428560-23bd1cdd-2836-42f7-97d7-3a53b9c17d66.png)

In the second phase, the algorithm looks for `z` into sub-arrays using Binary Search.
[[2]](https://www.baeldung.com/cs/exponential-search)

# Example

Let’s say we’re looking for a number at the 17th position in a very long array x. By testing the boundaries with the Exponential Search, we locate the portion of x that contains the number in 5 steps:

![Example](https://user-images.githubusercontent.com/110383852/207428639-aebf591e-d1b9-48a2-bbb6-835b9ea1c78a.png)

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

# Complexity (spoiler:  O(log m))

If `m` is the index of `z` in `x`, the time complexity of the first phase is `O(log m)`, as illustrated in the example above.

In the second phase, we run Binary Search on the sub-array whose size is:

![second phase](https://user-images.githubusercontent.com/110383852/207426969-0ebf98ce-1273-48a1-8e8e-588f675181b5.png)

The time complexity of Binary Search is `O(log n)` for an array of size `n`, so the complexity of the second phase of Exponential Search is:
  
![complexity of the second phase of Exponential Search](https://user-images.githubusercontent.com/110383852/207427175-509cb8e6-2576-4988-bd47-fd4f9a6d96ae.png)

So, the total combined runtime complexity of both phases is:

![total combined runtime complexity of both phases](https://user-images.githubusercontent.com/110383852/207427238-fa0c9e0d-e91a-4022-9550-fa7650fe5664.png)

From there, we see that Exponential Search pays off in the cases when `x` is very large, and the sought element is near the arrays’ beginning. [[2]](https://www.baeldung.com/cs/exponential-search)

# References

[1 en.wikipedia.org](https://en.wikipedia.org/wiki/Exponential_search)

[2 baeldung.com](https://www.baeldung.com/cs/exponential-search)

[3 techiedelight.com](https://www.techiedelight.com/ru/exponential-search/#:~:text=%D0%AD%D0%BA%D1%81%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%86%D0%B8%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9%20%D0%BF%D0%BE%D0%B8%D1%81%D0%BA%20%E2%80%94%20%D1%8D%D1%82%D0%BE%20%D0%B0%D0%BB%D0%B3%D0%BE%D1%80%D0%B8%D1%82%D0%BC%2C%20%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D1%83%D0%B5%D0%BC%D1%8B%D0%B9,%D0%BF%D0%BE%D0%B8%D1%81%D0%BA%20%D0%B2%20%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%D0%B0%D1%85%20%D1%8D%D1%82%D0%BE%D0%B3%D0%BE%20%D0%B4%D0%B8%D0%B0%D0%BF%D0%B0%D0%B7%D0%BE%D0%BD%D0%B0.)