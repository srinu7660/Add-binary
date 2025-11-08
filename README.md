# Add-binary
class Solution:     def addBinary(self,a,b):         i,j,c,r=len(a)-1,len(b)-1,0,[]         while i>=0 or j>=0 or c:             s=c+(int(a[i]) if i>=0 else 0)+(int(b[j]) if j>=0 else 0)             r.append(str(s%2))             c=s//2;i-=1;j-=1         return ''.join(r[::-1])
