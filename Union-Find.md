```Python3
from collections import defaultdict, Counter


class UF:
    def __init__(self):
        self._rank = Counter()
        self._parent = defaultdict()
        self._count = 0

    def add(self, data):
        if data not in self._parent:
            self._parent[data] = data
            self._count += 1

    def find(self, data):
        if self._parent.get(data) is None:
            raise ValueError(f"data {data} is not added")
        if self._parent[data] != data:
            self._parent[data] = self.find(self._parent[data])
        return self._parent[data] 
   
    def union(self, data1, data2) -> bool:
        root1, root2 = self.find(data1), self.find(data2)
        if root1 == root2:
            return
        if self._rank[root1] > self._rank[root2]:
            self._parent[root2] = root1
        elif self._rank[root1] < self._rank[root2]:
            self._parent[root1] = root2
        else:
            self._parent[root2] = root1
            self._rank[root1] += 1
        self._count -= 1

    def __len__(self):
        return self._count
```
