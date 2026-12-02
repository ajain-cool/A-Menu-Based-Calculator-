# A-Menu-Based-Calculator-
A calculator for doing basic mathematical operation as additon,subtraction,division, multiplication.
   
      #include <stdio.h>
      int main()
      {
    
     int a,b,n;
      do
      {
      
      printf("Enter a number equivalent        to the operations:");
      printf("\n Addition = 1 ");
       printf("\n Subtraction = 2 ");
    printf("\n Product = 3 ");
     printf("\n Division = 4");
     printf(" \n Exited = 5\n");           
     scanf("%d",&n);
    switch(n)
        {
            case 1:
            printf("Enter two numbers:");
            scanf("%d %d",&a,&b);
            printf("The addition of %d and %d is %d",a,b,a+b);
            break;

            case 2:
            printf("Enter two numbers:");
            scanf("%d %d",&a,&b);
            printf("The subtraction of %d and %d is %d",a,b,a-b);
            break;

            case 3:
            printf("Enter two numbers:");
            scanf("%d %d",&a,&b);
            printf("The product of %d and %d is %d",a,b,a*b);
            break;

            case 4:
            printf("Enter two numbers:");
            scanf("%d %d",&a,&b);

            if(b != 0)
            {
                printf("The division of %d and %d is %.2f",a,b,(float)a/b);
                
            }

            else
            {
                printf("The denominator is 0 hence the divsion of two numbers cannot be considered");
            }
                break;

            case 5:
            printf("Exit");
            break;

            
            default:
           printf("The number is not at the given range");
            break;
        }
     printf("\n \n");
    }
        while(n!=5);
    return(0);
    }
