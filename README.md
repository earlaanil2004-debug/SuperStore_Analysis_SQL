select * from superstore;
-- 1. Show all orders where `Profit` is negative. What’s the loss amount?
select *,profit
from superstore
where profit <0 ;


-- 2. List top 10 cities by total `Sales` in descending order.
select city,sum(sales) as Total_sales
from superstore
group by city
order by Total_sales desc
limit 10;


-- 3. Find all `Consumer` segment orders shipped via `Second Class`.
select Segment
from superstore
where Segment='Consumer' and ShipMode='SecondClass';


-- 4. Show distinct `Category` and `SubCategory` combinations available.
select distinct Category,SubCategory
from superstore;


-- 5. Get all orders from `California` state with `Discount > 0`.
select *
from superstore
where State='California' and Discount>0;


-- 6. Total `Sales` and `Profit` for each `Region`.
select Region,sum(Sales),sum(Profit)
from superstore
group by Region;


-- 7. Which `SubCategory` has the highest average `Profit`?
select SubCategory,avg(Profit) as high_avg
from superstore
group by SubCategory
order by high_avg desc
limit 1;


-- 8. Count of orders per `ShipMode`. Which mode is used most?
select ShipMode,count(*) as OrderCount
from superstore
group by ShipMode
order by OrderCount desc;


-- 9. Average `Discount` given in each category
select Category, avg(Discount) as Avg_Discount
from superstore
group by Category;


-- 10. Total `Quantity` sold for each `Category` in `South` region only.
select Category, sum(Quantity) as Total_Quantity
from superstore
where Region='South'
group by Category;



-- 11. Find cities where total `Sales > 10000` AND total `Profit < 0`.
select city,sum(Sales) as Total_Sales,sum(Profit) as Total_Profit
from superstore
group by city
having Total_Sales>10000 and Total_Profit<0;


-- 12. Show `Segment` wise profit margin = `SUM(Profit)/SUM(Sales) * 100`.
select Segment ,sum(Profit)/sum(sales)*100 as Profit_Margin
from superstore
group by Segment;


-- 13. List top 5 `State` by number of orders with `Discount = 0.5`.
select State,count(*) as OrderCount
from superstore
where Discount>=0.5
group by State
order by OrderCount desc
limit 5;


-- 14. Which `City` has max loss? Show city, total sales, total profit
select City,sum(Sales) as Total_Sales,sum(Profit) as Total_Profit 
from superstore
group by City
order by Total_Profit asc
limit 1;


-- 15. Orders where `Sales` amount is higher than average sales of that `SubCategory`.
select S.*
from superstore s
join(select SubCategory, avg(Sales) as AvgSales 
     from superstore
     group by SubCategory) as Avg_table on s.SubCategory=Avg_table.SubCategory where s.Sales=Avg_table.AvgSales;

     
-- 16. Rank `SubCategory` within each `Category` by total `Sales`.
select SubCategory,Category,sum(Sales) As TotalSales,
rank() over(partition by Category order by sum(Sales)) as rnk 
from superstore
group by SubCategory,Category;



-- 17. For each order, show `Profit` and also average profit of its `Category` using window function.
select *,avg(profit) over(partition by Category) as Avg_profit
from superstore;



-- 18. Categorize orders: `Profit > 100` = 'High', `0 to 100` = 'Medium', `<0` = 'Loss'. Count each.
select 
 case 
 when Profit>100 then 'High'
 when Profit>=0  then  'Medium'
 when Profit<0    then 'Loss'
 end as ProfitBucket,count(*) as OrderCount
 from superstore
 group by ProfitBucket;


 
-- 19. Find running total of `Sales` ordered by PostalCode.
select PostalCode,sum(Sales) over(order by PostalCode) as Runnig_total 
from superstore
limit 5;



-- 20. Show `State` where `Corporate` segment profit % is higher than `Consumer` segment.
with seg_profit as (
  select State, Segment, SUM(Profit)/SUM(Sales)*100 as Margin
  from superstore 
  group by State, Segment
)
select c.State 
from seg_profit c
join seg_profit co ON c.State = co.State
where  c.Segment = 'Consumer' and co.Segment = 'Corporate'
and co.Margin > c.Margin;

-- 21. If discount increases by 10%, which `SubCategory` will lose max profit?
select SubCategory,sum(Discount*0.01) as Discount
from superstore
group by SubCategory
order by Discount
limit 1;


-- 22. Identify 3 cities with highest sales but negative profit - business problem?
select City,sum(Profit) profit,sum(Sales) as Sales
from superstore
group by City
having sum(Profit)<0
order by sales
limit 1;


-- 23. Compare `Standard Class` vs `Second Class` shipping: which gives better profit per order?
select City, sum(Sales) AS Sales, sum(Profit) AS Profit 
from superstore 
group by City 
having sum(Profit) < 0 
order by Sales desc 
limit 3;



-- 24. Find customers if we had CustomerName: which `Segment` brings most profit per order?
select Segment, SUM(Profit)/COUNT(*) AS ProfitPerOrder 
from superstore 
group by Segment 
order by ProfitPerOrder desc;



-- 25. Create a query to find `Category` with worst profit margin and suggest 1 reason using `Discount` + `Quantity` data.
select Category, 
       sum(Profit)/sum(Sales)*100 as MarginPct,
       avg(Discount) as AvgDiscount,
       avg(Quantity) as AvgQty
from superstore 
group by Category 
order by MarginPct asc
limit 1;

