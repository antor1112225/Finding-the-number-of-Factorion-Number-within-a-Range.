# Finding-the-number-of-Factorion-Number-within-a-Range.
import java.util.Scanner;
public class FactorionNumber { static int factorial(int n) {
int fact = 1;

int i = 1;
while (i <= n) { fact *= i; i++;
}
return fact;
}
static boolean isFactorion(int num) { int temp = num;
int sum = 0;
while (temp > 0) {
int digit = temp % 10; sum += factorial(digit); temp /= 10;
}
return sum == num;
}
public static void main(String[] args) { Scanner sc = new Scanner(System.in);
System.out.print("Enter the lower bound of the range: "); int low = sc.nextInt();
System.out.print("Enter the upper bound of the range: "); int high = sc.nextInt();
System.out.println("Factorion numbers in the range:"); for (int i = low; i <= high; i++) {
if (isFactorion(i)) { System.out.println(i);
}
}

sc.close();
}
}
