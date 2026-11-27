# lastpostlabtask
#include<stdio.h>
#include<stdlib.h>
struct patient{
    int regnum;
    int days;
};
int main(){
    int initialcount,extracount,totalcount,totaldays=0;
printf("enter the initial number of registered patients");
scanf("%d",&initialcount);
    struct patient *p =(struct patient *)malloc(initialcount*sizeof(struct patient));
    if(p==NULL){
        printf("memory allocation failed");
return 1;
    }
    for(int i=0;i<initialcount;i++){
        printf("patient %d",i+1);
        printf("registered number");
        scanf("%d",&p[i].regnum);
        printf("admitted days");
        scanf("%d",&p[i].days);
    }
    printf("how many more patients were admitted");
    scanf("%d",&extracount);
    totalcount=initialcount+extracount;
    if(extracount>0){
        struct patient *t =(struct patient*)realloc(p,totalcount*sizeof(struct patient));
    
    
    if(t==NULL){
printf("memory allocation failed");
totalcount=initialcount;
    }p=t;
    for(int i=initialcount;i<totalcount;i++){
        printf(" patient %d",i+1);
        printf("enter registration number");
        scanf("%d",&p[i].regnum);
         printf("enter admitted days");
        scanf("%d",&p[i].days);

    }
}

    for(int i=0;i<totalcount;i++){
        printf("%d\t",p[i].regnum);
        printf("%d\t",p[i].days);
        totaldays+=p[i].days;
    }
printf(" totaldays %d\n",totaldays);

free(p);

}
# task 2
#include<stdio.h>
#include<stdlib.h>
int main(){
    int n,i;
    float total=0,avg=0;
    int *id;
    float *salary;
    printf("enter the number of employees");
    scanf("%d",&n);
    id=(int*)calloc(n,sizeof(int));
     salary=(float*)calloc(n,sizeof(float));
    if(id==NULL||salary==NULL){
        printf("memory allocation fail");
        return 1;
    }
  
    printf("enter id and salary of every employee");
    for(i=0;i<n;i++){
        printf(" employees %d\t",i+1);
        scanf("%d",&id[i]);
        scanf("%f",&salary[i]);
    }
    for(i=0;i<n;i++){
printf("\t id %d \n",id[i]);
printf("%.2f",salary[i]);
total+=salary[i];
    }
    printf("\ntotal %.2f\n",total);
    avg=total/n;
    printf("%.2f",avg);
    free(id);
    free(salary);
}
# task 3
#include<stdio.h>
#include<stdlib.h>
struct booking{
    int id,tickets;
};
int main(){
    float total=0;
    int initialcount,totalcount,extracount;
    int i;
    struct booking *b;
  
    printf("enter initialnumber of booking");
    scanf("%d",&initialcount);
    b=(struct booking *)malloc(initialcount*sizeof(struct booking));
    
    if(b==NULL){
printf("memory allocation failed");
return 1;
    }
    for(i=0;i<initialcount;i++){
        printf("bookings %d ",i+1);
        printf("booking id");
        scanf("%d",&b[i].id);
        printf("tickets");
        scanf("%d",&b[i].tickets);
    }
    printf("enter extra number of bookings");
    scanf("%d",&extracount);
    totalcount=initialcount+extracount;
    if(extracount>0){
        b=(struct booking *)realloc(b,totalcount*sizeof(struct booking));
    
    if(b==NULL){
        printf("memory allocation failed");
        return 1;
    }
    
    for(i=initialcount;i<totalcount;i++){
        printf("bookings %d ",i+1);
        printf("booking id");
        scanf("%d",&b[i].id);
        printf("tickets");
        scanf("%d",&b[i].tickets);
    }
}

for(i=0;i<totalcount;i++){
printf(" booking id %d , ticket %d ",b[i].id, b[i].tickets);
total+=b[i].tickets;
}
printf("total %.2f",total);
free(b);
};
# task 4
#include<stdio.h>
#include<stdlib.h>
struct vehicle{
    int number,hours;
};
int main(){
    int i,n;
   int totalcount, extracount;
   float total=0;
   
    printf("enter the number of vehicles");
    scanf("%d",&n);
   
 struct vehicle *arr=(struct vehicle*)calloc(n,sizeof(struct vehicle));
if(arr==NULL){
    printf("memory allocation failed");
    return 1;
}
printf("enter the parking hours of every vehicle");
for(i=0;i<n;i++){
printf("vehicle %d",i+1);
scanf("%d",&arr[i].number);
scanf("%d",&arr[i].hours);

};
printf("enter extra vehicles ");

scanf("%d",&extracount);
totalcount=n+extracount;
if(extracount>0){

    arr=(struct vehicle *)realloc(arr,totalcount*sizeof(struct vehicle));
if(arr==NULL){
     printf("memory allocation failed");
    return 1;
}

   
    for(i=n;i<totalcount;i++){
       printf("vehicle %d",i+1);
      scanf("%d",&arr[i].number);
      scanf("%d",&arr[i].hours);
    }
}

for(i=0;i<totalcount;i++){
    printf("%d",arr[i].number);
    printf("%d",arr[i].hours);
    total+=arr[i].hours;
}

printf("total %.2f",total);
free(arr);
}
# task 5
#include<stdio.h>
#include<stdlib.h>
int main(){
    int initialcount,extracount,i,totalcount,cancel;
    int *ptr,found=0;
    printf("enter the initialcount");
    scanf("%d",&initialcount);
    ptr=(int *)malloc(initialcount*sizeof(initialcount));
    if(ptr==NULL){
        printf("memory allocation failed");
        return 1;
    }
    for(i=0;i<initialcount;i++){
printf("registration %d",i+1);
scanf("%d",&ptr[i]);
    }
    printf("how many additional student registered");
    scanf("%d",&extracount);
    totalcount=initialcount+extracount;
    if(extracount>0){
        ptr=(int *)realloc(ptr,totalcount*sizeof(int));
        if(ptr==NULL){
            printf("memory allocation failed");
            return 1;
        }
        for(i=initialcount;i<totalcount;i++){
            printf("student %d",i+1);
            scanf("%d",&ptr[i]);
        }
    }
    printf("enter student id to cancel the registration");
    scanf("%d",&cancel);
    if(cancel!=-1){
        for(i=0;i<totalcount;i++){
            if(ptr[i]==cancel){
                found=1;
                for(int j=i;j<totalcount-1;j++){
                ptr[j]=ptr[j+1];
                }totalcount--;
                printf("registration for student id cancelled %d",cancel);
                break;
            }
        }
        if(!found){
            printf("registration for student id not found %d",cancel);
        }
    }
    for (int i = 0; i < totalcount; i++) {
        printf("Student %d ID: %d\n", i + 1, ptr[i]);
    }
    free(ptr);
}




free(p);

}
