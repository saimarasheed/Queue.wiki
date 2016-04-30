package normal;


public class Queue {

    public int[] Queue = new int[10];

    public int front;

    public int rear;

    
 Queue()

 {

     this.front=-1;

     this.rear=-1;

 }

 public void enQueue(int n)

 {

     if(front==-1)

         front = 0;

     if(rear == 10-1)

     {

         System.out.println("Queue is already full");

     }

     else

     {

       rear = rear+1;

       Queue[rear] = n;

     }

 }

 
 public void deQueue()

 {

     if(front==-1)

     {

         System.out.println("Queue is already empty");

     }

     else

     {

         front=front+1;

     }

 }

 public void display()

 {

     System.out.println("Queue objects ");

     for(int i=front; i<=rear; i++)

     {

         System.out.println(Queue[i]);

     }

 }

 public static void main (String[] a)

 {

    Queue obj = new Queue();

    obj.enQueue(10);

    obj.enQueue(20);

    obj.enQueue(30);

    obj.enQueue(40);

    obj.display();

    obj.deQueue();

    obj.display();

    
 }

    
}
