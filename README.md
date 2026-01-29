class LeetCodeProblem
{
    public static void main(String[] args)
    {
        int[] arr={10,1,3,4,5};
        int profit=0;
        for(int i=0;i<arr.length-1;i++)
        {
            for(int j=1;j<arr.length;j++)
            {
                int temp=arr[j]-arr[i];
                if(profit<temp)
                {
                   profit=temp; 
                }
            }
        }
        System.out.println(profit);
    }
}
