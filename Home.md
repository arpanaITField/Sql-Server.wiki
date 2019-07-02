
--SELECT dbo.ufnMultiplePoInvoices()  
create Function [dbo].[ufnMultipleCustomerInvoices](  
@InvoiceID as int  
)  
returns varchAR(250) as  
Begin  
  
  
declare @tmp varchar(250)  
SET @tmp = ''  
--select @tmp = @tmp + username + ', ' from #user  
   
select @tmp = @tmp + P.CustomerPONbr + ', '  from tblInvoicePurchaseOrder I inner join tblPurchaseOrders P
  on i.PurchaseOrderID=p.PurchaseOrderID WHERE	I.InvoiceID=@InvoiceID  
  
RETURN SUBSTRING(@tmp, 0, LEN(@tmp))  
  
     --declare @BookCount as int;  
     --Select @BookCount = Count(Title_id)  
     --from Titles;  
     --return @BookCount;  
  
end;

--ISNULL((SELECT dbo.ufnMultiplePoInvoices(dbo.tblInvoices.InvoiceID) AS Expr1), 'ram')
--ISNULL((SELECT dbo.[ufnMultipleCustomerInvoices](1380) AS Expr1), 'ram')

--ISNULL((SELECT dbo.ufnMultiplePoInvoices(dbo.tblInvoicePurchaseOrder.InvoiceID) AS Expr1), 'ram')
