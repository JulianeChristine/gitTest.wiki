import java.util.Scanner;
 public class Stack {
     
    static int[] stack = new int[5];
     static int n = 5, top = -1;
    
    static void push(int stck) {
        if (top >= n - 1)
           System.out.println("Stack Overflow");
        else {
             top++;
            stack[top] = stck;
        }
    }
    
    static void pop() {
        if (top <= -1)
            System.out.println("Stack Underflow");
         else {
             System.out.println("The popped element is " + stack[top]);
             top--;
         }
     }
     
     static void display() {
         if (top >= 0) {
             System.out.print("Stack elements are: ");
          for (int i = top; i >= 0; i--)
                 System.out.print(stack[i] + " ");
             System.out.println();
         } else
             System.out.println("Stack is empty");
     }
     
     public static void main(String[] args) {
         
         Scanner scanner = new Scanner(System.in);
         int ch, stck;
         System.out.println("1) Push in stack");
         System.out.println("2) Pop from stack");
         System.out.println("3) Display stack");
         System.out.println("4) Exit");
         
         do {
             System.out.print("Enter choice: ");
             ch = scanner.nextInt();
             switch (ch) {
                 case 1: {
                     System.out.print("Enter value to be pushed: ");
                     stck = scanner.nextInt();
                     push(stck);
                     break;
                 }
                 case 2: {
                     pop();
                     break;
                 }
                 case 3: {
                     display();
                     break;
                 }
                 case 4: {
                     System.out.println("Exit");
                     break;
                 }
                 default: {
                     System.out.println("Invalid Choice");
                 }
             }
         } while (ch != 4);
         scanner.close();
     }
 }   
