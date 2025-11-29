# innotech_emboonlin_exercises
1. Create a function to print an equilateral triangle using (*)  
export function generateTriangle(rows: number): string {
  let triangle = "";
  for (let i = 1; i <= rows; i++) {
    const spaces = " ".repeat(rows - i);
    const stars = "* ".repeat(i);
    triangle += spaces + stars + "\n";
  }
  return triangle;
}

​​2. Write a function to sort an array using Bubble Sort  [5, 3, 8, 1, 2]
export function bubbleSort(arr: number[]): number[] {
  let n = arr.length;
  for (let i = 0; i < n - 1; i++) {
    for (let j = 0; j < n - i - 1; j++) {
      if (arr[j] > arr[j + 1]) {
        // swap
        let temp = arr[j];
        arr[j] = arr[j + 1];
        arr[j + 1] = temp;
      }
    }
  }
  return arr;
}

3. Write a function to check whether a given number is a prime number (n) 
export function isPrime(n) {
  if (n <= 1) return false;
  for (let i = 2; i <= Math.sqrt(n); i++) {
    if (n % i === 0) {
      return false;
    }
  }
  return true;
}
4. ​​Write a function to find the maximum number and second maximum number in a List  
[5, 1, 8, 3, 8, 2]
const nums = [5, 1, 8, 3, 8, 2];
console.log(findMaxAndSecondMax(nums));
// Output: { max: 8, secondMax: 5 }

5. Database Optimization
Write an optimized SQL query to find the top 5 customers who spent the most in the last 6 months.
SELECT 
    c.name,
    c.email,
    SUM(o.total_amount) AS total_spent
FROM customers c
JOIN orders o 
    ON c.email = o.customer_id   -- change if customer_id is different!
WHERE o.created_at >= CURRENT_DATE - INTERVAL '6 MONTH'
GROUP BY c.name, c.email
ORDER BY total_spent DESC
LIMIT 5;
Write an optimized SQL query to fetch orders with their items in a single query (avoiding the N+1 problem).
SELECT 
    o.order_id,
    o.total_amount,
    o.created_at,
    oi.product_id,
    oi.quantity,
    oi.price
FROM orders o
LEFT JOIN orderItems oi 
    ON o.order_id = oi.order_id
ORDER BY o.order_id;
8. Which HTTP header helps prevent Clickjacking attacks?
  b. X-Frame-Options 

9. Which HTTP status code is returned when a resource is successfully created? 
  b. 201

10. What is the primary security risk if user inputs are not sanitized in an SQL query?
b. SQL Injection

11. Javascript
Description: 
Write a function to count the working days of the provided year.
Provided holiday dates
Half a day of Saturday
Sunday
7 January
13,14,15 April
9 November
function countWorkingDays(year) {
  // List of holidays (month is 0-indexed in JS Date)
  const holidays = [
    new Date(year, 0, 7),   // 7 January
    new Date(year, 3, 13),  // 13 April
    new Date(year, 3, 14),  // 14 April
    new Date(year, 3, 15),  // 15 April
    new Date(year, 10, 9),  // 9 November
  ];

  let workingDays = 0;

  // Iterate over each day of the year
  const startDate = new Date(year, 0, 1);
  const endDate = new Date(year, 11, 31);

  for (let d = new Date(startDate); d <= endDate; d.setDate(d.getDate() + 1)) {
    const day = d.getDay(); // 0 = Sunday, 6 = Saturday

    // Check if it's a holiday
    const isHoliday = holidays.some(
      (h) => h.getDate() === d.getDate() && h.getMonth() === d.getMonth()
    );

    if (isHoliday || day === 0) {
      // Skip Sundays and holidays
      continue;
    } else if (day === 6) {
      // Half-day for Saturday
      workingDays += 0.5;
    } else {
      workingDays += 1;
    }
  }

  return workingDays;
}

console.log("Working days in 2025:", countWorkingDays(2025));

12. MySQL
Table: staffs
#id (PK)
name
sex (M or F)
date_of_birth 
address
Phone

Table: positions
#id (PK)
staff_id
position
start_date
end_date (If this is the current position, the end_date value will be null)

1. Please set each field's data type and length in all the above tables’ fields.
staffs table:
Field
Data Type
Notes/Length
id
INT
Primary Key, Auto Increment
name
VARCHAR(100)
Staff name
sex
CHAR(1)
'M' or 'F'
date_of_birth
DATE
address
VARCHAR(255)
phone
VARCHAR(20)
To store country codes, etc.
positions table:
Field
Data Type
Notes/Length
id
INT
Primary Key, Auto Increment
staff_id
INT
Foreign Key referencing staffs(id)
position
VARCHAR(100)
Job title
start_date
DATE
end_date
DATE
NULL if current position

2. Write a raw query to select data for the following list.

SELECT 
    s.id AS "Staff ID",
    s.name AS "Name",
    s.sex AS "Sex",
    s.date_of_birth AS "Date of Birth",
    s.address AS "Address",
    s.phone AS "Phone",
    p.position AS "Current Position"
FROM staffs s
LEFT JOIN positions p
    ON s.id = p.staff_id
WHERE p.end_date IS NULL;


3. Write a raw query to select staff who have worked more than 5 years. 
SELECT 
    s.id AS "Staff ID",
    s.name AS "Name",
    s.sex AS "Sex",
    s.date_of_birth AS "Date of Birth",
    s.address AS "Address",
    s.phone AS "Phone",
    p.position AS "Current Position"
FROM staffs s
LEFT JOIN positions p
    ON s.id = p.staff_id
WHERE 
    TIMESTAMPDIFF(YEAR, p.start_date, IFNULL(p.end_date, CURDATE())) > 5;

7. Fill in (?) with a specific value as below
   A.13
   D.6
6. Please choose the correct answer for this logic below
   1. 12
   2. D
   3. C
   4. B
   5. D




