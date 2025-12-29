# majorityElement
class solution:   def majorityElement(self,nums:list[int]):    n=len(nums)    d={}         for i in range(len(num)):             if nums[i] in d:                 d[nums[i]]+=1             else:                 d[nums[i]]+=1   for key,value in d.items():  if value>n//1:    return key num=list(map(int,input().split())) print(majorityElement(nums))
