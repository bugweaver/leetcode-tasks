# Номер 1
## Тема: Списки и базовые циклы

1. Two Sum
Решение:
```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        for i in range(len(nums)):
            for j in range(i+1, len(nums)):
                if nums[i] + nums[j] == target:
                    return [i, j]
```
*Time complexity: $O(n^2)$*
*Space complexity: $O(1)$*

2. Remove element
Решение:
```python
class Solution:
    def removeElement(self, nums: list[int], val: int) -> int:
        count = 0
        for num in nums:
            if num != val:
                nums[count] = num
                count += 1
        return count
```
*Time complexity: $O(n)$*
*Space complexity: $O(1)$*


# Номер 2
## Тема: Списки и индексы

3. Remove duplicates from sorted array
```python
class Solution:
    def removeDuplicates(self, nums: list[int]) -> int:
        count = 1
        for i in range(1, len(nums)):
            if nums[i] != nums[i-1]:
                nums[count] = nums[i]
                count += 1
  
        return count     
```

*Time complexity: $O(n)$*
*Space complexity: $O(1)$*

4. Merge Sorted Array
```python
class Solution:
    def merge(self, nums1: list[int], m: int, nums2: list[int], n: int) -> None:
        i = m - 1
        j = n - 1
        k = m + n - 1
        while i >= 0 and j >= 0:
            if nums1[i] > nums2[j]:
                nums1[k] = nums1[i]
                k-=1
                i-=1
            else:
                nums1[k] = nums2[j]
                k-=1
                j-=1
        
        if i < 0 and j >=0:
            while j >= 0:
                nums1[k] = nums2[j]
                k-=1
                j-=1
```

*Time complexity: $O(m + n)$*
*Space complexity: $O(1)$*

# Номер 3
## Тема: Множества (set)

5. Single Number
```python
class Solution:
    def singleNumber(self, nums: list[int]) -> int:
        result = 0
        for i in nums:
            result^=i
        return result
```

*Time complexity: $O(n)$*
*Space complexity: $O(1)$*

6. Contains Duplicate
```python
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        return len(set(nums)) != len(nums)
```

*Time complexity: $O(n)$*
*Space complexity: $O(n)$*


# Номер 4
## Тема: Пересечения и уникальные элементы

7. Intersection of Two Arrays
```python
class Solution:
    def intersection(self, nums1: list[int], nums2: list[int]) -> list[int]:
        a = set(nums1)
        b = set(nums2)

        return list(a & b)
```

*Time complexity: $O(n + m)$*
*Space complexity: $O(n + m)$*


8. Happy Number
```python
class Solution:
    def isHappy(self, n: int) -> bool:
        result = n
        results = set()
        while result != 1:
            k = 0
            temp = result
            while temp > 0:
                k += (temp%10)**2
                temp //= 10
            if k in results:
                return False
            results.add(k)
            result = k
        return True
```

*Time complexity: $O(tlog(n))$*
*Space complexity: $O(t)$*


# Номер 5
## Тема: Словари (dict)

9. Valid Anagram
```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        freq_s = {}
        freq_t = {}

        for i in s:
            freq_s[i] = freq_s.get(i, 0) + 1
        for j in t:
            freq_t[j] = freq_t.get(j, 0) + 1

        return freq_s == freq_t
```

*Time complexity: $O(n)$*
*Space complexity: $O(1)$*

10. First Unique Character in a String
```python
class Solution:
    def firstUniqChar(self, s: str) -> int:
        freq_s = {}
        for i in s:
            freq_s[i] = freq_s.get(i, 0) + 1
        for index, char in enumerate(s):
            if freq_s[char] == 1:
                return index  
        return -1
```

*Time complexity: $O(n)$*
*Space complexity: $O(1)$*

# Номер 6
## Тема: Функции и генераторы

11. Find All Numbers Disappeared in an Array
```python
class Solution:
    def findDisappearedNumbers(self, nums: list[int]) -> list[int]:
        set_nums = set(nums)
        return [x for x in range(1, len(nums) + 1) if x not in set_nums]
```

*Time complexity: $O(n)$*
*Space complexity: $O(n)$*

12. Pascal's Triangle
```python
class Solution:
    def generate(self, numRows: int) -> list[list[int]]:
        result = [[1]]
        for i in range(1, numRows):
            row = [1]
            for j in range(1, len(result[-1])):
                row.append(result[-1][j-1] + result[-1][j])
            row.append(1)
            result.append(row)
        return result
```

*Time complexity: $O(n^2)$*
*Space complexity: $O(n^2)$*

# Номер 7
## Тема: Множества + словари

13. Contains Duplicate II
```python
class Solution:
    def containsNearbyDuplicate(self, nums: list[int], k: int) -> bool:
        s_nums = set()
        for index, number in enumerate(nums):
            if number in s_nums:
                return True
            s_nums.add(number)
            if index >= k:
                s_nums.remove(nums[index-k])
        return False
```

*Time complexity: $O(n)$*
*Space complexity: $O(min(n,k))$*

14. Intersection of Two Arrays II
```python
class Solution:
    def intersect(self, nums1: list[int], nums2: list[int]) -> list[int]:
        c_nums1 = {}
        c_nums2 = {}
        for i in nums1:
            c_nums1[i] = c_nums1.get(i, 0) + 1
        for j in nums2:
            c_nums2[j] = c_nums2.get(j, 0) + 1

        result = []

        for i in c_nums1:
            if i in c_nums2:
                for j in range(min(c_nums1[i], c_nums2[i])):
                    result.append(i)
        return result
```

*Time complexity: $O(n+m)$*
*Space complexity: $O(1)$*

# Номер 8
## Тема: Продвинутые словари

15. Group Anagrams
```python
from collections import defaultdict

class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        d = defaultdict(list)
        for word in strs:
            sorted_word = "".join(sorted(word))
            d[sorted_word].append(word)
        
        return list(d.values())
```

*Time complexity: $O(n * klogk)$*
*Space complexity: $O(nk)$*

16. Top K Frequent Elements
```python
from collections import defaultdict

class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        d = defaultdict(int)

        for num in nums:
            d[num] += 1
        
        return sorted(d, key=lambda x: d[x] ,reverse=True)[0:k]
```

*Time complexity: $O(nlogn)$*
*Space complexity: $O(n)$*

# Номер 9
## Тема: Комбинация структур

17. Longest Consecutive Sequence
```python
class Solution:
    def longestConsecutive(self, nums: list[int]) -> int:
        nums_set = set(nums)
        count = 0
        max_count = 0
        for num in nums_set:
            if num-1 not in nums_set:
                count = 1
                while True:
                    if num+1 in nums_set:
                        count += 1
                        num += 1
                    else:
                        max_count = max(max_count, count)
                        break
        
        return max_count
```

*Time complexity: $O(n)$*
*Space complexity: $O(n)$*

18. Subarray Sum Equals K
```python
from collections import defaultdict

class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
        d = defaultdict(int)
        count = 0
        prefix_count = 0
        d[prefix_count] = 1
        for i in nums:
            prefix_count += i
            x = prefix_count - k
            count+=d[x]
            d[prefix_count] += 1
        
        return count
```

*Time complexity: $O(n)$*
*Space complexity: $O(n)$*

# Номер 10
## Тема: Финальный день: функции + множества + логика

19. 3Sum
```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:
        result = set()
        processed = set()

        for i in range(len(nums)):
            if nums[i] in processed:
                continue

            processed.add(nums[i])
            seen = set()

            for j in range(i + 1, len(nums)):
                k = -(nums[i] + nums[j])

                if k in seen:
                    result.add(tuple(sorted((nums[i], nums[j], k))))

                seen.add(nums[j])

        return [list(i) for i in result]
```

*Time complexity: $O(n^2)$*
*Space complexity: $O(n)$*

20. Missing Number
```python
class Solution:
    def missingNumber(self, nums: list[int]) -> int:
        n = len(nums) + 1
        expected_sum = (n(n + 1)) / 2
        return expected_sum - sum(nums)
```

*Time complexity: $O(n)$*
*Space complexity: $O(1)$*