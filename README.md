# Maximum-Value-of-a-String-in-an-Array
class Solution:
    def maximumValue(self, strs: list[str]) -> int:
        res=[]
        for i in strs:
            if i.isdigit():
               res.append(int(i))
            else:
               res.append(len(i))
        return max(res)
