# 1.Addition of two numbers

``` csharp

namespace Ex01
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Enter 1st number : ");
            int a = int.Parse(Console.ReadLine());

            Console.WriteLine("Enter 2nd number : ");
            int b = int.Parse(Console.ReadLine());

            int sum = a + b;

            Console.WriteLine("Sum = " + sum);

        }
    }
}
```

# 2.Write a C# program to calculate "area of circle" based on the given "radius" value. Note radius is 3.14

``` 
namespace AreaOfCircle
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Enter radius : ");
            double r = double.Parse(Console.ReadLine());

            double area = r * r * 3.14;

            Console.WriteLine("Area of circle : " + area);
        }
    }
}


```

# 3.Write a program to find out "category of height" based on the given height of a person (in inches), using "if". 
Note: 1 inch = 2.54 centimeter You need to convert the input value (inches) into centimeters.

``` 
namespace category_of_height
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter height in inches : ");
            double inch = double.Parse(Console.ReadLine());

            double h_cm = 2.54 * inch;

            if (h_cm < 150)
                Console.WriteLine("Person is short, height is "+ h_cm +"cm");

            else if (h_cm >= 150 && h_cm <= 165)
                Console.WriteLine("Person is average, height is " + h_cm + "cm");

            else if (h_cm > 165 && h_cm <= 180)
                Console.WriteLine("Person is Tall, height is " + h_cm + "cm");

            else
                Console.WriteLine("Person is Very Tall, height is " + h_cm + "cm");
            
        }
    }
}


```

# 4.Write a C# program to get nearest thousands of given integer number. Here, let name the input value as "number".

```
namespace NearestThousand
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.Write("Enter any number :");
            float num = float.Parse(Console.ReadLine());

            int nearest = (int)(Math.Round(num / 1000) * 1000);

            Console.WriteLine("Nearest thousand : " + nearest);

        }
    }
}

// 2740 / 1000.0 = 2.74
// Math.Round(2.74) = 3
// 3 * 1000 = 3000

```
