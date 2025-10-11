# Learning-And-Project-of-PowerBI

### 👋 Amazon & Flipkart Sales Dashboard Project : ###
This project is a detailed report I created using Power BI. My goal was to find out who is selling the most between Amazon and Flipkart, and to help the business make smart decisions.

### My Data Source : ### 
I used a sample sales dataset for this project. I created this data for practice with the help of Google Gemini AI.

### 🧠 DAX : ###
I used DAX to create special "smart numbers" called Measures (like Total_Sales_M). These numbers are the most important part because they make the dashboard "live" and "interactive."

### 1. Total_Sales_M : ###
    SUM('Sales_Data'[Total_Sales])
   - What it means : It just adds up all the money the company earned from sales.
   - Why I used it : If you click on the 'Amazon' filter, this DAX number immediately shows only Amazon's total sales. A simple calculation would not change! It is always live.

### 2. Avg_Order_Value_M : ###
    DIVIDE([Total_Sales_M], [Total_Orders_M])  
   - What it means : "How much money does one customer spend on average in one purchase?"
   - The Benefit : This helps the business understand which customer groups are the most valuable. If one region has a very high Average Spend, the company knows 
     where to focus its marketing.

### 3. Profit_M : ###
    [Total_Sales_M] * 0.20
  - What it means : I guessed that the company keeps 20% of the sales money as profit. This number shows the total estimated profit.

  - The Benefit : This is the most important number! It helps the business focus on actual profit, not just on selling many items.
   
### 🔎 Key Insights I Found : ###
  - The Sales Battle: My dashboard showed that [Amazon/Flipkart] sold the most, but the Profit_M measure helped me find out who was more profitable.

  - The Return Problem: The Delivery Status chart showed an alarming X% of orders were Returned. This is a HUGE warning sign for the company to fix its delivery or 
   product quality fast.
