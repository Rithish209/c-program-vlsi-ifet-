#include <stdio.h>

void problem1_simple_calculator(void) {
    int a, b;
    printf("Enter first number: ");
    scanf("%d", &a);
    printf("Enter second number: ");
    scanf("%d", &b);

    printf("Addition = %d\n", a + b);
    printf("Subtraction = %d\n", a - b);
    printf("Multiplication = %d\n", a * b);
    printf("Division = %d\n", a / b);
    printf("Remainder = %d\n", a % b);
}

void problem2_student_marks(void) {
    float s1, s2, s3, s4, s5, total, average, percentage;
    printf("Enter marks of 5 subjects: ");
    scanf("%f %f %f %f %f", &s1, &s2, &s3, &s4, &s5);

    total = s1 + s2 + s3 + s4 + s5;
    average = total / 5.0f;
    percentage = (total / 500.0f) * 100.0f;

    printf("Total marks = %.2f\n", total);
    printf("Average marks = %.2f\n", average);
    printf("Percentage = %.2f%%\n", percentage);
}

void problem3_shopping_bill(void) {
    float p1, p2, p3, total;
    int q1, q2, q3;

    printf("Enter product 1 price and quantity: ");
    scanf("%f %d", &p1, &q1);
    printf("Enter product 2 price and quantity: ");
    scanf("%f %d", &p2, &q2);
    printf("Enter product 3 price and quantity: ");
    scanf("%f %d", &p3, &q3);

    total = (p1 * q1) + (p2 * q2) + (p3 * q3);
    printf("Total bill amount = %.2f\n", total);
}

void problem4_employee_salary(void) {
    float basic, hra, da, gross;
    printf("Enter basic salary: ");
    scanf("%f", &basic);

    hra = basic * 0.20f;
    da = basic * 0.10f;
    gross = basic + hra + da;

    printf("HRA = %.2f\n", hra);
    printf("DA = %.2f\n", da);
    printf("Gross salary = %.2f\n", gross);
}

void problem5_rectangle_circle(void) {
    float length, breadth, radius;
    float rect_area, rect_perimeter, circle_area, circle_circumference;
    float pi = 3.14f;

    printf("Enter length and breadth of rectangle: ");
    scanf("%f %f", &length, &breadth);
    printf("Enter radius of circle: ");
    scanf("%f", &radius);

    rect_area = length * breadth;
    rect_perimeter = 2.0f * (length + breadth);
    circle_area = pi * radius * radius;
    circle_circumference = 2.0f * pi * radius;

    printf("Rectangle area = %.2f\n", rect_area);
    printf("Rectangle perimeter = %.2f\n", rect_perimeter);
    printf("Circle area = %.2f\n", circle_area);
    printf("Circle circumference = %.2f\n", circle_circumference);
}

void problem6_days_to_ymd(void) {
    int total_days, years, months, days, rem;
    printf("Enter total days: ");
    scanf("%d", &total_days);

    years = total_days / 365;
    rem = total_days % 365;
    months = rem / 30;
    days = rem % 30;

    printf("Years = %d\n", years);
    printf("Months = %d\n", months);
    printf("Days = %d\n", days);
}

void problem7_seconds_to_hms(void) {
    int total_sec, hours, minutes, seconds, rem;
    printf("Enter total seconds: ");
    scanf("%d", &total_sec);

    hours = total_sec / 3600;
    rem = total_sec % 3600;
    minutes = rem / 60;
    seconds = rem % 60;

    printf("Hours = %d, Minutes = %d, Seconds = %d\n", hours, minutes, seconds);
}

void problem8_minutes_to_dhm(void) {
    int total_min, days, hours, minutes, rem;
    printf("Enter total minutes: ");
    scanf("%d", &total_min);

    days = total_min / 1440;
    rem = total_min % 1440;
    hours = rem / 60;
    minutes = rem % 60;

    printf("Days = %d, Hours = %d, Minutes = %d\n", days, hours, minutes);
}

void problem9_divide_chocolates(void) {
    int chocolates, students, each_gets, remaining;
    printf("Total chocolates: ");
    scanf("%d", &chocolates);
    printf("Number of students: ");
    scanf("%d", &students);

    each_gets = chocolates / students;
    remaining = chocolates % students;

    printf("Each student gets = %d\n", each_gets);
    printf("Remaining chocolates = %d\n", remaining);
}

void problem10_currency_notes(void) {
    int amount, n500, n200, n100, n50, n10, rem;
    printf("Enter amount: ");
    scanf("%d", &amount);

    n500 = amount / 500;
    rem = amount % 500;
    n200 = rem / 200;
    rem = rem % 200;
    n100 = rem / 100;
    rem = rem % 100;
    n50 = rem / 50;
    rem = rem % 50;
    n10 = rem / 10;
    rem = rem % 10;

    printf("500 Notes = %d\n", n500);
    printf("200 Notes = %d\n", n200);
    printf("100 Notes = %d\n", n100);
    printf("50 Notes = %d\n", n50);
    printf("10 Notes = %d\n", n10);
    printf("Remaining = %d\n", rem);
}

void problem11_sum_of_digits(void) {
    int num, d1, d2, d3, sum;
    printf("Enter a number: ");
    scanf("%d", &num);

    d1 = num / 100;
    d2 = (num % 100) / 10;
    d3 = num % 10;
    sum = d1 + d2 + d3;

    printf("Sum of digits = %d\n", sum);
}

void problem12_reverse_three_digit(void) {
    int num, d1, d2, d3, rev;
    printf("Enter a number: ");
    scanf("%d", &num);

    d1 = num / 100;
    d2 = (num % 100) / 10;
    d3 = num % 10;
    rev = (d3 * 100) + (d2 * 10) + d1;

    printf("Reversed number = %d\n", rev);
}

void problem13_product_of_digits(void) {
    int num, d1, d2, d3, prod;
    printf("Enter a number: ");
    scanf("%d", &num);

    d1 = num / 100;
    d2 = (num % 100) / 10;
    d3 = num % 10;
    prod = d1 * d2 * d3;

    printf("Product of digits = %d\n", prod);
}

void problem14_four_digit_separate(void) {
    int num, d1, d2, d3, d4;
    printf("Enter a number: ");
    scanf("%d", &num);

    d1 = num / 1000;
    d2 = (num % 1000) / 100;
    d3 = (num % 100) / 10;
    d4 = num % 10;

    printf("First digit = %d\n", d1);
    printf("Second digit = %d\n", d2);
    printf("Third digit = %d\n", d3);
    printf("Fourth digit = %d\n", d4);
}

void problem15_swap_first_last_three_digit(void) {
    int num, d1, d2, d3, swapped;
    printf("Enter a number: ");
    scanf("%d", &num);

    d1 = num / 100;
    d2 = (num % 100) / 10;
    d3 = num % 10;
    swapped = (d3 * 100) + (d2 * 10) + d1;

    printf("After swapping = %d\n", swapped);
}

void problem16_atm_withdrawal(void) {
    int amount, n500, n200, n100, rem;
    printf("Enter amount: ");
    scanf("%d", &amount);

    n500 = amount / 500;
    rem = amount % 500;
    n200 = rem / 200;
    rem = rem % 200;
    n100 = rem / 100;
    rem = rem % 100;

    printf("500 Notes = %d\n", n500);
    printf("200 Notes = %d\n", n200);
    printf("100 Notes = %d\n", n100);
    printf("Remaining = %d\n", rem);
}

void problem17_distance_km_m_cm(void) {
    int total_cm, km, m, cm, rem;
    printf("Enter distance in cm: ");
    scanf("%d", &total_cm);

    km = total_cm / 100000;
    rem = total_cm % 100000;
    m = rem / 100;
    cm = rem % 100;

    printf("Kilometres = %d\n", km);
    printf("Metres = %d\n", m);
    printf("Centimetres = %d\n", cm);
}

void problem18_task_time_dhms(void) {
    int total_sec, days, hours, minutes, seconds, rem;
    printf("Enter total seconds: ");
    scanf("%d", &total_sec);

    days = total_sec / 86400;
    rem = total_sec % 86400;
    hours = rem / 3600;
    rem = rem % 3600;
    minutes = rem / 60;
    seconds = rem % 60;

    printf("Days = %d\n", days);
    printf("Hours = %d\n", hours);
    printf("Minutes = %d\n", minutes);
    printf("Seconds = %d\n", seconds);
}

void problem19_place_values(void) {
    int num, d1, d2, d3, h_val, t_val, u_val, sum;
    printf("Enter number: ");
    scanf("%d", &num);

    d1 = num / 100;
    d2 = (num % 100) / 10;
    d3 = num % 10;

    h_val = d1 * 100;
    t_val = d2 * 10;
    u_val = d3;
    sum = h_val + t_val + u_val;

    printf("Hundreds place value = %d\n", h_val);
    printf("Tens place value = %d\n", t_val);
    printf("Units place value = %d\n", u_val);
    printf("Sum of place values = %d\n", sum);
}

void problem20_monthly_payments(void) {
    int amount, months, monthly_payment, remaining;
    printf("Total amount: ");
    scanf("%d", &amount);
    printf("Number of months: ");
    scanf("%d", &months);

    monthly_payment = amount / months;
    remaining = amount % months;

    printf("Monthly payment = %d\n", monthly_payment);
    printf("Remaining amount = %d\n", remaining);
}

int main(void) {
    problem1_simple_calculator();
    problem2_student_marks();
    problem3_shopping_bill();
    problem4_employee_salary();
    problem5_rectangle_circle();
    problem6_days_to_ymd();
    problem7_seconds_to_hms();
    problem8_minutes_to_dhm();
    problem9_divide_chocolates();
    problem10_currency_notes();
    problem11_sum_of_digits();
    problem12_reverse_three_digit();
    problem13_product_of_digits();
    problem14_four_digit_separate();
    problem15_swap_first_last_three_digit();
    problem16_atm_withdrawal();
    problem17_distance_km_m_cm();
    problem18_task_time_dhms();
    problem19_place_values();
    problem20_monthly_payments();
    return 0;
}
