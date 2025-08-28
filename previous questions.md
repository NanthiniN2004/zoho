## 1. Print the word with odd letters as
````java[]
P M
R A
 O R
 G
 O R
R A
P M


import java.util.*;
public class Main
{
	public static void main(String[] args) {
		Scanner s=new Scanner(System.in);
		String str=s.next();
		int n=str.length();
		for(int i=0;i<n;i++)
		{
		    for(int j=0;j<n;j++)
		    {
		        if(i==j)
		        {
		            System.out.print(str.charAt(i));
		        }
		        else if(j==(n-1-i))
		        {
		            System.out.print(str.charAt(n-1-i));
		        }
		        else 
		        {
		            System.out.print(" ");
		        }
		    }
		    System.out.println();
		}
	}
}


`````


import java.util.*;
public class Main
{ 
    public static int findweight(int n)
    {
        int res=(int)Math.sqrt(n);
        int weight=0;
        if(res*res==n)
        {
            weight+=5;
        }
        if(n%4==0 && n%6==0)
        {
            weight+=4;
        }
        if(n%2==0)
        {
            weight+=3;
        }
        return weight;
    }
	public static void main(String[] args) {
		Scanner s=new Scanner(System.in);
		int n=s.nextInt();
		int[] a=new int[n];
		int[] res=new int[2*n];
		for(int i=0;i<n;i++)
		{
		    a[i]=s.nextInt();
		}
		for(int i=0;i<n-1;i++)
		{
		    for(int j=0;j<n-1-i;j++)
		    {
		        if(findweight(a[j])<findweight(a[j+1]))
		        {
		            int temp=a[j];
		            a[j]=a[j+1];
		            a[j+1]=temp;
		        }
		    }
		}
		for(int i=0;i<n;i++)
		{
		    System.out.println("<" + a[i]+","+findweight(a[i])+">");
		}
	}
}


`````
import java.util.*;
public class Main
{
    public static String removeparanthesis(String str)
    {
        StringBuilder sb=new StringBuilder();
        HashSet<Integer> invalid=new HashSet<>();
        Stack<Integer> s=new Stack<>();
         for(int i=0;i<str.length();i++)
         {
             char ch=str.charAt(i);
             if(ch=='(')
             {
                 s.push(i);
             }
             else if(ch==')'){
                 if(!s.isEmpty())
                 {
                   s.pop();
                 }
                 else{
                     invalid.add(i);
                 }
             }
         }
          while (!s.isEmpty()) {
            invalid.add(s.pop());
        }
        for(int i=0;i<str.length();i++)
        {
            if(!invalid.contains(i))
            {
                sb.append(str.charAt(i));
            }
        }
        return sb.toString();
    }
    public static String convert(int n)
    {
        String res=" ";
        while(n>0)
        {
            n--;
            char ch=(char)('A'+(n%26));
            res+=ch;
            n/=26;
        }
        return res;
    }
    public static int find(String[][] family,String search)
    {
        List<String> res=new ArrayList<>();
           List<String> child=new ArrayList<>();
        for(int i=0;i<family.length;i++)
        {
            if(family[i][1].equals(search))
            {
              child.add(family[i][0]);
            }
        }
        for(String chi:child)
        {
            for(int i=0;i<family.length;i++)
            {
                if(family[i][1].equals(chi))
                {
                    res.add(family[i][1]);
                }
            }
        }
        return res.size();
    }
    public static String expand(String str)
    {
        StringBuilder sb=new StringBuilder();
        for(int i=0;i<str.length();i++)
        {
            char ch=str.charAt(i);
            if(Character.isLetter(ch))
            {
              int j=i+1;
              int count=0;
              while(j<str.length() && Character.isDigit(str.charAt(j)))
              {
                  count=count*10+(str.charAt(j)-'0');
                  j++;
              }
              if(count==0)count=1;
               for(int k=0;k<count;k++)
              {
                sb.append(str.charAt(i));
              }
              i=j-1;
            }
        }
        return sb.toString();
    }
    public static String reverse(String str)
    {
        StringBuilder sb=new StringBuilder();
        String[] res=str.split("\\s+");
        for(int i=res.length-1;i>=0;i--)
        {
            sb.append(res[i]);
            if(i!=0)sb.append(" ");
        }
        return sb.toString();
    }

    
	public static void main(String[] args) {
		Scanner s=new Scanner(System.in);
		String str=s.nextLine();
	/*String res=removeparanthesis(str);
		System.out.println(res);
		int n=s.nextInt();
		System.out.println(convert(n));
		String family[][]={ {"luke", "shaw"},
                         {"wayne", "rooney"},
                          {"rooney", "ronaldo"},
                          {"shaw", "rooney"}
		    
		};
		String search="ronaldo";
		System.out.println(find(family,search));*/
		System.out.println(reverse(str));
		
		
	}
}

`````
import java.util.*;
public class Main
{ 
    public static int findweight(int n)
    {
        int res=(int)Math.sqrt(n);
        int weight=0;
        if(res*res==n)
        {
            weight+=5;
        }
        if(n%4==0 && n%6==0)
        {
            weight+=4;
        }
        if(n%2==0)
        {
            weight+=3;
        }
        return weight;
    }
    public static int[] alternatesorting(int[] a,int n)
    {
        int[] res=new int[n];
        int k=0;
        Arrays.sort(a);
        int left=0,right=n-1;
        while(left<=right){
            if(left!=right)
            {
            res[k++]=a[right--];
             res[k++]=a[left++];
            }
            else{
                 res[k++]=a[left++];
            
            }
       
        }
        return res;
    }
    public static void pattern(int n)
{
    String prev="1";
    System.out.println(prev);
    for(int i=2;i<=n;i++)
    {
       StringBuilder sb=new StringBuilder();
        int count=1;
        for(int j=1;j<prev.length();j++)
        {
            if(prev.charAt(j)==prev.charAt(j-1))
            {
                count++;
            }
            else{
                sb.append(count).append(prev.charAt(j-1));
                count=1;
            }
        }

         sb.append(count).append(prev.charAt(prev.length() - 1));
          prev = sb.toString();
         System.out.println(prev);
    }
}

    public static int[] sorting(int[] a,int n)
    {
        for(int i=0;i<n;i+=2)
        {
            for(int j=i+2;j<n;j+=2)
            {
                if(a[i]<a[j])
                {
                    int temp=a[i];
                    a[i]=a[j];
                    a[j]=temp;
                }
            }
        }
          for(int i=1;i<n;i+=2)
        {
            for(int j=i+2;j<n;j+=2)
            {
                if(a[i]>a[j])
                {
                    int temp=a[i];
                    a[i]=a[j];
                    a[j]=temp;
                }
            }
        }
        return a;
    }
	public static void main(String[] args) {
		Scanner s=new Scanner(System.in);
		int n=s.nextInt();
	/*	int[] a=new int[n];
		int[] res=new int[2*n];
		for(int i=0;i<n;i++)
		{
		    a[i]=s.nextInt();
		}*/
	/*or(int i=0;i<n-1;i++)
		{
		    for(int j=0;j<n-1-i;j++)
		    {
		        if(findweight(a[j])>findweight(a[j+1]))
		        {
		            int temp=a[j];
		            a[j]=a[j+1];
		            a[j+1]=temp;
		        }
		    }
		}
		for(int i=0;i<n;i++)
		{
		    System.out.println("<" + a[i]+","+findweight(a[i])+">");
		}*/
	//	int[] result=alternatesorting(a,n);
	/*	int[] result=sorting(a,n);
		for(int num:result)
		{
		    System.out.print(num+" ");
		}*/
		pattern(n);
		
	}
}

`````


import java.util.*;
public class Main
{ 
    public static int findweight(int n)
    {
        int res=(int)Math.sqrt(n);
        int weight=0;
        if(res*res==n)
        {
            weight+=5;
        }
        if(n%4==0 && n%6==0)
        {
            weight+=4;
        }
        if(n%2==0)
        {
            weight+=3;
        }
        return weight;
    }
    public static int[] alternatesorting(int[] a,int n)
    {
        int[] res=new int[n];
        int k=0;
        Arrays.sort(a);
        int left=0,right=n-1;
        while(left<=right){
            if(left!=right)
            {
            res[k++]=a[right--];
             res[k++]=a[left++];
            }
            else{
                 res[k++]=a[left++];
            
            }
       
        }
        return res;
    }
    public static void pattern(int n)
{
    String prev="1";
    System.out.println(prev);
    for(int i=2;i<=n;i++)
    {
       StringBuilder sb=new StringBuilder();
        int count=1;
        for(int j=1;j<prev.length();j++)
        {
            if(prev.charAt(j)==prev.charAt(j-1))
            {
                count++;
            }
            else{
                sb.append(count).append(prev.charAt(j-1));
                count=1;
            }
        }

         sb.append(count).append(prev.charAt(prev.length() - 1));
          prev = sb.toString();
         System.out.println(prev);
    }
}

    public static int[] sorting(int[] a,int n)
    {
        for(int i=0;i<n;i+=2)
        {
            for(int j=i+2;j<n;j+=2)
            {
                if(a[i]<a[j])
                {
                    int temp=a[i];
                    a[i]=a[j];
                    a[j]=temp;
                }
            }
        }
          for(int i=1;i<n;i+=2)
        {
            for(int j=i+2;j<n;j+=2)
            {
                if(a[i]>a[j])
                {
                    int temp=a[i];
                    a[i]=a[j];
                    a[j]=temp;
                }
            }
        }
        return a;
    }
    public static int[] merge(int[] a,int[] b,int n,int m)
    {
        int i=0,j=0;
        int k=0;
        int[] res=new int[n+m];
        while(i<a.length && j<b.length)
        {
            if(a[i]<b[j])
            {
                res[k++]=a[i];
                i++;
            }
            else if(b[j]>a[i])
            {
                res[k++]=b[j];
                j++;
            }
            else if(a[i]==b[j])
            {
                res[k++]=a[i];
                i++;
                j++;
            }
        }
        while(i<n)
        {
            res[k++]=a[i++];
        }
          while(j<m)
        {
            res[k++]=b[j++];
        }
       // return res;
        return Arrays.copyOf(res, k);

    }
	public static void main(String[] args) {
		Scanner s=new Scanner(System.in);
		int n=s.nextInt();
	/*	int[] a=new int[n];
	
		for(int i=0;i<n;i++)
		{
		    a[i]=s.nextInt();
		}
		int[] res=new int[2*n];
    	for(int i=0;i<n-1;i++)
		{
		    for(int j=0;j<n-1-i;j++)
		    {
		        if(findweight(a[j])>findweight(a[j+1]))
		        {
		            int temp=a[j];
		            a[j]=a[j+1];
		            a[j+1]=temp;
		        }
		    }
		}
		for(int i=0;i<n;i++)
		{
		    System.out.println("<" + a[i]+","+findweight(a[i])+">");
		}*/
	//	int[] result=alternatesorting(a,n);
	/*	int[] result=sorting(a,n);
		for(int num:result)
		{
		    System.out.print(num+" ");
		}
		pattern(n);*/
		int[] a=new int[n];
		for(int i=0;i<n;i++)
		{
		    a[i]=s.nextInt();
		}
		int m=s.nextInt();
		int[] b=new int[m];
		for(int i=0;i<m;i++)
		{
		    b[i]=s.nextInt();
		}
		int[] result=merge(a,b,n,m);
		for(int num:result)
		{
		    System.out.print(num+" ");
		}
		
		
	}
}

