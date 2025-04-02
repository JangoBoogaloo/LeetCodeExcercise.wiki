## [bisect](https://docs.python.org/3/library/bisect.html)

Instead of manually write binary search. Use [`bisect_left` or `bisect_right`](https://github.com/JangoBoogaloo/LeetCodeExcercise/blob/main/leetcodePython/BinarySearch/bisect_cheat.py)
```Python
from bisect import bisect_left, bisect_right


if __name__ == '__main__':
    print(bisect_left([1,1], 1))  #0
    print(bisect_right([1,1], 1)) #2

    print(bisect_left([1,1], 0)) #0
    print(bisect_right([1,1], 0)) #0

    print(bisect_left([1,1], 2)) #2
    print(bisect_right([1,1], 2)) #2
```


## [accumulate](https://docs.python.org/3/library/itertools.html#itertools.accumulate) (Prefix Ops: +, *, max ....)
```Python
    print(list(accumulate([1, 1, 1, 1, 1])))

    1, 2, 3, 4, 5
```

## [cache](https://docs.python.org/3/library/functools.html) (Nice trick for DP)
```Python
@cache
def factorial(n):
    return n * factorial(n-1) if n else 1

>>> factorial(10)      # no previously cached result, makes 11 recursive calls
3628800
>>> factorial(5)       # just looks up cached value result
120
>>> factorial(12)      # makes two new recursive calls, the other 10 are cached
479001600
```
⚠️ Manually DP caching might still be faster than decorator

## [combination](https://docs.python.org/3/library/itertools.html#itertools.combinations)
```Python
a = ["a", "b", "c"]
print(list(combinations(a, 2)))

[('a', 'b'), ('a', 'c'), ('b', 'c')]
```

## [permutation](https://docs.python.org/3/library/itertools.html#itertools.combinations)
```Python
a = ["a", "b", "c"]
print(list(permutations(a, 2)))

[('a', 'b'), ('a', 'c'), ('b', 'a'), ('b', 'c'), ('c', 'a'), ('c', 'b')]
```

## [heapq](https://docs.python.org/3/library/heapq.html)
By default it is min heap


## Custom Compare

### Sort
```Python
    data = [(1, 1), (2, 3), (3, 1)]
    data.sort(key=lambda x: x[0] + x[1])
    print(data) 
    # [(1, 1), (3, 1), (2, 3)]
```

### Data Structure: [`__lt__`](https://www.pynerds.com/python-classes-lt-method/)

```Python
class Word:
    def __init__(self, word: str, freq: int):
        self.word = word
        self.freq = freq

    def __lt__(self, other):
        return self.freq < other.freq or (self.freq == other.freq and self.word > other.word)
```