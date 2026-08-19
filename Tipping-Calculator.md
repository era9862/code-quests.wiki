Created a tipping calculator for users to know how much to pay for. 

# What does the project do:
1. A welcome to tipping calculator message.
2. Ask couple of questions to know how much to pay for:
> * What the total bill was?
> * What percentage would you like to tip?
> * How many people would like to split the bill?
3. Does an equation to the total cost for each person
> * convert percentage to decimals: `tip * percent / 100`
> * get the tip amount from bill: `tip_decimal * total_bill cost`
> * add the tip to bill: `total_bill_cost + tip_amount`
> * divide the total bill with tip by the amount of people splitting: `total_bil_with_tip / total_people`
4. A message displays" Each person pays ${cost}"

# Display
Welcome to the Tip Calculator  
What was the total bill? $_100_  
What percentage of the tip would you like to give? %_20_  
How many people are you splitting? _5_  
Each person should pay $24.00

***
# Skills:
* input()
* print()
* used f"...{variable}" in print statements so we can use the variables in the messages
* used basic math operations like addition, multiplication, and division 
* used format() to round exact amount of decimals
* organization
> * comments
> * adding a cover comment to describe page
***
# What I learned:
Used the format() function to display the exact amount of decimal places. For example, for money you would like 2 decimals places even it does not have change ($24.00)