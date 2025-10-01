use mydb;

-- 1 --

SELECT *, (select customer_id from orders where id=od.order_id) as customer_id 
FROM mydb.order_details od;

-- 2 --

SELECT * FROM mydb.order_details od
where od.order_id in (select id from orders where shipper_id=3);

-- 3 --

SELECT order_id,AVG(quantity) as `average quantity` 
FROM (select * from order_details where quantity>10) as temp_table
group by order_id;

-- 4 --

with temp_table as(
select * from order_details where quantity>10)

SELECT order_id, AVG(quantity) as `average quantity` FROM temp_table
group by order_id;

-- 5 --

SELECT * FROM mydb.order_details;

DROP FUNCTION IF EXISTS divideNumbers;

DELIMITER //

Create Function divideNumbers(table_value float, input_number float)
returns float
deterministic
no sql
begin
declare result float default 0.0;
set result=table_value/input_number;
return result;
end // 

DELIMITER ; 

select quantity,divideNumbers(quantity,4) as `divided by 4` from order_details;