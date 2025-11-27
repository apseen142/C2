# C2
The program two numbers 
#include<stdio.h>
int main() {
int arr[]={10,20,30,40,50};
int *p=arr;
printf("arr[0]=%d \n",*p);
printf("arr[1]=%d \n",*(p+1));
printf("arr[2]=%d \n",*(p+2));
printf("arr[3]=%d \n",*(p+3));
printf("p+3= %p \n",(void*)(p+3));



    return 0;
}

