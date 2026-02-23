# leet
A sequence of numbers is called an arithmetic progression if the difference between any two consecutive elements is the same.
Given an array of numbers arr, return true if the array can be rearranged to form an arithmetic progression. Otherwise, return false.
Example 1:
Input: arr = [3,5,1]
Output: true
Explanation: We can reorder the elements as [1,3,5] or [5,3,1] with differences 2 and -2 respectively, between each consecutive elements.

class Solution(object):  #classs
    def canMakeArithmeticProgression(self, a): #method
        a.sort() #to sort the array so we can get the difference constant  
        return all(a[1]-a[0] == a[i]-a[i-1] for i in range(2,len(a)))  
        #we do not need abs here it will by default same since it is in ascending order 
        #return will return true if all the for loop answers will be true 

        
