# EXP NO:11 C PROGRAM TO DISPLAY STACK ELEMENTS USING AN ARRAY.

## Aim:
To write a C program to display stack elements using an array.
## Algorithm:
1.	Include Necessary Header Files
2.	Declare Global Variables
3.	Define the Display Function
4.	Main Function (or Other Relevant Code)
5.	Initialize the stack and top as needed.
6.	Perform stack operations (push, pop, etc.).
7.	Use the display function to visualize the stack's contents
 
## Program:
```
#include <stdio.h>
#define MAX 100

int main()
{
    int stack[MAX], n, i, top = -1;

    printf("Enter the number of elements: ");
    scanf("%d", &n);

    printf("Enter the stack elements: ");
    for(i = 0; i < n; i++)
    {
        scanf("%d", &stack[i]);
        top++;
    }

    printf("Stack elements are:\n");
    for(i = top; i >= 0; i--)
    {
        printf("%d\n", stack[i]);
    }

    return 0;
}
```
# Output:
<img width="643" height="338" alt="image" src="https://github.com/user-attachments/assets/c9dfc60f-687c-4f81-a739-ab440790605e" />

## Result:
Thus, the program to display stack elements using an array is verified successfully.
 

# EXP NO:12  PROGRAM TO PUSH THE GIVEN ELEMENT IN TO A STACK USING ARRAY.
## Aim:
To create a C program to push the given element in to a stack using array.
Algorithm:
1.	Declare global variables for the stack size, top index, and the stack itself.
2.	Define the push function to add a floating-point number to the stack.
3.	Initialize the stack size, top index, and the stack itself.
4.	Call the push function as needed.
 
## Program:
```
#include <stdio.h>
#define MAX 100

int main()
{
    int stack[MAX], n, top = -1, item, i;

    printf("Enter stack size: ");
    scanf("%d", &n);

    printf("Enter number of elements: ");
    scanf("%d", &item);

    if(top == n - 1)
    {
        printf("Stack Overflow");
    }
    else
    {
        top++;
        stack[top] = item;
        printf("Element pushed successfully\n");
    }

    printf("Stack elements are:\n");

    for(i = top; i >= 0; i--)
    {
        printf("%d\n", stack[i]);
    }

    return 0;
}
```
## Output:
<img width="421" height="237" alt="image" src="https://github.com/user-attachments/assets/d82aa1e1-c671-400d-ba27-743651116416" />

## Result:
Thus, the program to push the given element in to a stack using array is verified successfully


 
# EXP NO:13 C PROGRAM TO DISPLAY QUEUE ELEMENTS USING ARRAY.
## Aim:
To write a C program to display queue elements using array

## Algorithm:
1.	Declare global variables for the queue, rear, front, and iteration.
2.	Define the display function to print the elements of the queue.
3.	Initialize the queue, rear, and front as needed.
4.	Call the display function and perform other queue operations as needed.
 
## Program:
```
#include <stdio.h>
#define MAX 100

int main()
{
    int queue[MAX], n, i;
    int front = 0, rear = -1;

    printf("Enter the number of elements: ");
    scanf("%d", &n);

    printf("Enter queue elements: ");
    for(i = 0; i < n; i++)
    {
        scanf("%d", &queue[i]);
        rear++;
    }

    printf("Queue elements are:\n");
    for(i = front; i <= rear; i++)
    {
        printf("%d ", queue[i]);
    }

    return 0;
}
```
## Output:

<img width="531" height="300" alt="image" src="https://github.com/user-attachments/assets/e7a6f2b9-1938-43c3-8273-51c94f47eb30" />

## Result:
Thus, the program to display queue elements using array is verified successfully.


 
# EXP NO:14 C PROGRAM TO INSERT ELEMENTS IN QUEUE USING ARRAY.
## Aim:
To write a C program to insert elements in queue using array.

## Algorithm:
1.	Declare global variables for the size, rear, front, and the queue itself.
2.	Define the enqueue function to add a float to the queue.
3.	Initialize the rear, front, and size of the queue as needed.
4.	Call the enqueue function as needed.

## Program:
```
#include <stdio.h>
#define MAX 100

int main()
{
    int queue[MAX], n, i;
    int front = -1, rear = -1;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++)
    {
        if(rear == MAX - 1)
        {
            printf("Queue Overflow");
            return 0;
        }

        printf("Enter element: ");
        scanf("%d", &queue[i]);

        if(front == -1)
            front = 0;

        rear++;
    }

    printf("Queue elements are:\n");

    for(i = front; i <= rear; i++)
    {
        printf("%d ", queue[i]);
    }

    return 0;
}
```
## Output:
<img width="505" height="298" alt="image" src="https://github.com/user-attachments/assets/273cbc6b-5f20-4db4-abf5-2dd363e912f8" />


## Result:
Thus, the program to insert elements in queue using array is verified successfully.



 
# EXP NO:15 C FUNCTION TO DELETE ELEMENTS IN QUEUE USING ARRAY

## Aim:

To create a function in C that deletes an element from a queue implemented using an array.

## Algorithm:

1.	Check if the Queue is Empty
o	If the front pointer is -1, it means the queue is empty, and there are no elements to delete. Print a message indicating that the queue is empty.
2.	Delete the Front Element
o	If the queue is not empty, the element at the front index is deleted.
o	Increment the front pointer by 1 to remove the element and point to the next element in the queue.
3.	Check if the Queue Becomes Empty After Deletion:
o	After deletion, check if the front pointer has passed the rear pointer (front > rear). If this is true, reset both front and rear to -1, indicating that the queue is now empty.
4.	End the Function.



## Program:
```
#include <stdio.h>
#define MAX 100

int queue[MAX], front = 0, rear = -1;

void deleteQueue()
{
    if (front > rear)
    {
        printf("Queue Underflow\n");
    }
    else
    {
        printf("Deleted element: %d\n", queue[front]);
        front++;
    }
}

int main()
{
    int n, i;

    printf("Enter number of elements: ");
    scanf("%d", &n);

    for (i = 0; i < n; i++)
    {
        printf("Enter element: ");
        scanf("%d", &queue[++rear]);
    }

    printf("Queue elements are: ");
    for (i = front; i <= rear; i++)
    {
        printf("%d ", queue[i]);
    }

    printf("\n");

    deleteQueue();

    printf("Queue after deletion: ");
    for (i = front; i <= rear; i++)
    {
        printf("%d ", queue[i]);
    }

    return 0;
}
```
## Output:
<img width="575" height="331" alt="image" src="https://github.com/user-attachments/assets/d07d57b4-d90f-4477-ace8-afa27d75e116" />

## Result:
Thus, the function that deletes an element from a queue implemented using an array is verified successfully.
