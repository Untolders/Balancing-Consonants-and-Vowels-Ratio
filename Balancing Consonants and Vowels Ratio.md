You are given an array of strings arr[], where each arr[i] consists of lowercase english alphabets. You need to find the number of balanced strings in arr[] which can be formed by concatinating one or more contiguous strings of arr[].
A balanced string contains the equal number of vowels and consonants. 

Examples:
```
Input: arr[] = ["aeio", "aa", "bc", "ot", "cdbd"]
Output: 4
Explanation: arr[0..4], arr[1..2], arr[1..3], arr[3..3] are the balanced substrings with equal consonants and vowels.
```
```
Input: arr[] = ["ab", "be"]
Output: 3
Explanation: arr[0..0], arr[0..1], arr[1..1] are the balanced substrings with equal consonants and vowels.
```
```
Input: arr[] = ["tz", "gfg", "ae"]
Output: 0
Explanation: There is no such balanced substring present in arr[] with equal consonants and vowels.
```
Constraints:
1 ≤ arr.size() ≤ 105
1 ≤ arr[i].size() ≤ 105
Total number of lowercase english characters in arr[] is lesser than 105.

```cpp
class Solution {
  public:
    int countBalanced(vector<string>& arr) {
        unordered_map<int,int>mp;
        int vowel=0,cons=0;
        mp[0]=1;
        int n=arr.size();
        int count=0;
        for(int i=0;i<n;i++){
            string s=arr[i];
            for(int j=0;j<s.size();j++){
                if(s[j]=='a' || s[j]=='e' || s[j]=='i' || s[j]=='o' || s[j]=='u'){
                    vowel++;
                }
                else{
                    cons++;
                }
            }
            int diff=vowel-cons;
            count+=mp[diff];
            mp[diff]++;
        }
        return count;
    }
};
```
