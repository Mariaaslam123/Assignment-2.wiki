package Stack;


public class Stack{

    public int[] stk=new int[10];

    
    public int top;


public Stack(){

    this.top=-1;

}


public boolean isFull(){

    if(this.top==10-1) {

        return true;

    }

    else {

        return false;

    }

}

public boolean isEmpty(){

    if(this.top==-1)
 
    {

        return true;

    }

    else
 
    {

        return false;

    }

}

public void push(int num)


{

    if(isFull()==true)
 
    {

        System.out.println("stack is full");

    }

    else

    {

        this.top=this.top+1;

        stk[this.top]=num;

    }

}

public void display(){

    if(isEmpty()==true)

    {

        System.out.println("stack is empty");

    }

    else

    {

        System.out.println("\ndisplay the stack elements:");

        for(int c=this.top;c>=0;c--) {

            System.out.print(stack1[c] + " ");


        }

        System.out.println();

    }

}

public int pop(){

    int num = 0;

    if(isEmpty()==true)

    {

        System.out.print("stack is empty, not possible to pop any element");

    }

    else

    {

        System.out.print("pop element=");

        num=this.stk[this.top];

        this.top=this.top-1;

        System.out.print(number + "     ");


    }

    return  num;


}

public static void main(String[] args)

{

   Stack obj=new Stack();

    obj.push(100);

    obj.push(240);

    obj.push(341);

    obj.display();

    obj.pop();

    obj.display();

}

}

