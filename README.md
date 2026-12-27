# Minimum-Maximum-using-pointer

C PROGRAM:

```c
#include<stdio.h>
void minmax(int arr[],int len,int *min,int *max)
{
*min=*max=arr[0];
int i;
for(i=1;i<len;i++)
{
if(arr[i]> *max)
{
*max=arr[i];
}
if(arr[i]< *min)
{
*min=arr[i];
}
}
int main()
{
int a[]={2,16,18};
int min,max;
int len=sizeof(a)/sizeof(a[0]);
minmax(a,len,&min,&max);
printf("minimum:%d\n maximum:%d",min,max);
return 0;
}
```