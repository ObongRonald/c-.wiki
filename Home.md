Welcome to the c- wiki!
using System;
public class Program
{
    public static void Main(string[] args)
    {
        int year;
                Console.WriteLine ("Enter the year");
                year=Convert.ToInt32(Console.ReadLine());
                switch(year %4==0)
                {
                    case true when year%100!=0 ||year % 400==0;
                    Console.WriteLine("{0} is a leap year", year);
                    break;
                    default;
                    Console.WriteLine("{0} is not a leap year", year);
                    break;
      }
    }
}