# day3-code-to-grow
#include <stdio.h>

int main()
 {
int units;
float bill;
const float meter_charge = 50.0;
printf("Enter total units consumed: ");
scanf("%d", &units);
if (units <= 100)
{
bill = units * 3.00;
}
else if (units <= 200)
{
bill = 100 * 3.00 + (units - 100) * 4.50;
}
else if (units <= 300)
{
bill = 100 * 3.00 + 100 * 4.50 + (units - 200) * 6.00;
}
else
{
bill = 100 * 3.00 + 100 * 4.50 + 100 * 6.00 + (units - 300) * 8.00;
}
bill+= meter_charge;
printf("Electricity Bill Summary");
printf("Units Consumed: %d",units);
printf("Total Bill including %.2f meter charge:%2f",meter_charge,bill);
return 0;
}
