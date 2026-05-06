# Intermediate Power BI and Intro to Jupyter Notebook

## Introduction

For this assignment, I took my original Power BI report from Assignment 1 and improved it by adding more advanced features. The goal was to make the report more interactive and closer to what you would expect in a real-world dashboard. I also worked with Jupyter Notebook to connect to SQL Server and run some basic data analysis using Python.

---

## Power BI Improvements

The main improvements I made in Power BI were adding navigation, slicers, and a Top 5 visual.

I created a second page and added buttons using bookmarks so users can switch between pages easily. This makes the report feel more like an actual application instead of just static visuals.

I also added a donut chart that shows the top 5 states based on total unemployment claims. This helps focus on the most important data instead of showing everything at once.

Another key feature I added was a date slicer. This allows the user to filter the data dynamically and see how the results change over time. It makes the report much more interactive.

---

## DAX Measures

To support the visuals, I created a few DAX measures.

I started with a basic measure to calculate total unemployment claims. Then I added logic to rank states and filter down to only the top 5. This made it easier to control what shows up in the visual without relying too much on built-in filters.

I also moved the measures into a separate measure table. This helps keep things organized and is something that is commonly done in professional Power BI models.

---

## Jupyter Notebook Work

For the Jupyter Notebook portion, I connected to the SQL Server database and pulled data from my unemployment table.

I ran a simple query to return the top 10 rows just to confirm the connection was working. After that, I used pandas to load the data into a dataframe and display it.

I also ran a query to get the top 5 states based on total claims. This was similar to what I did in Power BI, but done using SQL and Python instead.

This part of the assignment showed how Python can be used alongside SQL to check and explore data before using it in reports.

---

## Bing COVID Data Reflection

The Bing COVID data example showed how important data quality is. If the data is not clean or structured properly, it can lead to incorrect results in your report.

It also showed that just because data exists does not mean it is ready to use. You still need to validate it and make sure things like data types and values are correct.

---

## Conclusion

Overall, this assignment helped me understand how different tools work together.

Power BI is useful for building dashboards and visuals, SQL is used to pull the data, and Python (through Jupyter Notebook) can be used to analyze and validate it.

Being able to use all three together is important for real-world data and analytics work.