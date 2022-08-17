USE Paws
GO
SET ANSI_NULLS, QUOTED_IDENTIFIER ON
GO
--ReportBankingListTotal '1','1','2019-10-16 08:24:00.000','2019-10-16 23:24:00.000'
CREATE PROCEDURE [dbo].[ReportBankingListTotal] 
 @ReportCode   SMALLINT,    --report code for the listing
 @ClinicCSV   NVARCHAR(MAX) = NULL, --CSV list of clinic codes for transactions - use NULL for all clinics
 @StartDate   DATETIME = NULL,  --transaction start date
 @EndDate   DATETIME = NULL  --transaction end date
 with encryption
AS
BEGIN
set @StartDate=CONVERT(datetime,@StartDate)
set @EndDate=CONVERT(datetime,@EndDate)
 SET NOCOUNT ON;
 DECLARE @tblTrans TABLE (
  [Transaction Number] NVARCHAR(50) PRIMARY KEY
 ) 
 -- build parameterised search query
 DECLARE @SQL  NVARCHAR(MAX),
   @params  NVARCHAR(MAX)
 SELECT @sql = '
  SELECT T.[Transaction Number]
  FROM [Transaction] T INNER JOIN [Transaction Type] TT ON T.[Transaction Type] = TT.[Type Code]
  WHERE TT.[Debit Credit Code]=0
  and t.[Client Number]!=''1005700''
  and t.[Transaction Number] not in(select trans.[Transaction Number] from VisitStatus vs inner join [Transaction] trans on vs.Visit_Number=trans.[Visit Number]
where vs.[Transaction_type]=101 
and trans.[Transaction Type] in (1,7,8,9,2))
  '
  --print @sql
 IF @ClinicCSV IS NOT NULL
  SELECT @SQL = @SQL + N' AND T.[Clinic Code] IN (SELECT * FROM dbo.fn_generalGetTableFromCSV(@ClinicCSV))'
 IF @StartDate IS NOT NULL
  SELECT @SQL = @SQL + N' AND T.[created Date]>=@StartDate'
 IF @EndDate IS NOT NULL
  SELECT @SQL = @SQL + N' AND T.[created Date]<=@EndDate'
 SELECT @params =  N'@ClinicCSV   NVARCHAR(MAX),
      @StartDate   DATETIME,
      @EndDate   DATETIME'
     --print @SQL 
 INSERT INTO @tblTrans
 EXEC sp_executesql @SQL, @params, @ClinicCSV, @StartDate, @EndDate
 declare @Cash numeric(18,2)
 declare @CashTAX numeric(18,2)
 declare @Cashcount bigint
 declare @Cheque numeric(18,2)
 declare @Chequecount bigint
 declare @BankTrans numeric(18,2)
 declare @BankTransTAX numeric(18,2)
 declare @Card numeric(18,2)
 declare @CardTAX numeric(18,2)
 declare @Cardcount bigint
 declare @Pos numeric(18,2)
 declare @PosTax numeric(18,2)
 declare @Poscount bigint
 declare @CashDIRECTSALE numeric(18,2)
 declare @ChequeDIRECTSALE numeric(18,2)
 declare @POSDIRECTSALE numeric(18,2)
 declare @CardDIRECTSALE numeric(18,2)
 declare @DIRECTCount bigint
   SELECT  @Cash=SUM(CASE WHEN [Transaction Type]=1 THEN [Transaction Amount] ELSE 0 END),@Cashcount=count(*),
   @CashTAX=SUM(CASE WHEN [Transaction Type]=1 THEN [Transaction Tax] ELSE 0 END) 
FROM @tblTrans TK INNER JOIN [Transaction] T ON T.[Transaction Number] = TK.[Transaction Number] LEFT JOIN [Client] C ON T.[Client Number] = C.[Client Number]
 INNER JOIN [Transaction Type] TT ON T.[Transaction Type] = TT.[Type Code] 
WHERE T.[Transaction Type]=1 AND T.[ExcludeFromBalances] = 0
and t.[Created Date]>=@StartDate and t.[Created Date]<=@EndDate
and t.[Transaction Number] not in(select t.[Transaction Number] from VisitStatus vs inner join [Transaction] t on convert(datetime,convert(varchar,vs.Assign_Date,106))= convert(datetime,convert(varchar,t.[Transaction Date])) and Received_pay=[Transaction Amount]
and vs.[transaction number]=t.[Transaction Number]
where vs.[Transaction_type]=101 
and t.[Transaction Type] in(1,7,9,8,2)
and [created Date]>=@StartDate
and [created Date]<=@EndDate)
   SELECT  @BankTrans=SUM(CASE WHEN [Transaction Type]=2 THEN [Transaction Amount] ELSE 0 END),@Cashcount=count(*),
   @BankTransTAX=SUM(CASE WHEN [Transaction Type]=2 THEN [Transaction Tax] ELSE 0 END) 
FROM @tblTrans TK INNER JOIN [Transaction] T ON T.[Transaction Number] = TK.[Transaction Number] LEFT JOIN [Client] C ON T.[Client Number] = C.[Client Number]
 INNER JOIN [Transaction Type] TT ON T.[Transaction Type] = TT.[Type Code] 
WHERE T.[Transaction Type]=2 AND T.[ExcludeFromBalances] = 0
and t.[created Date]>=@StartDate and t.[created Date]<=@EndDate
SELECT  @Cheque=SUM(CASE WHEN [Transaction Type]=7 THEN [Transaction Amount] ELSE 0 END), @Chequecount=count(*)
 FROM  
@tblTrans TK INNER JOIN [Transaction] T ON T.[Transaction Number] = TK.[Transaction Number] LEFT JOIN [Client] C 
ON T.[Client Number] = C.[Client Number] INNER JOIN [Transaction Type] TT ON T.[Transaction Type] = TT.[Type Code] 
 WHERE T.[Transaction Type]=7 AND T.[ExcludeFromBalances] = 0
 and t.[created Date]>=@StartDate and t.[created Date]<=@EndDate
SELECT  @Card=SUM(CASE WHEN [Transaction Type]=9 THEN [Transaction Amount] ELSE 0 END), @Cardcount=count(*),
@CardTAX=SUM(CASE WHEN [Transaction Type]=9 THEN [Transaction Tax] ELSE 0 END)
 FROM  
@tblTrans TK INNER JOIN [Transaction] T ON T.[Transaction Number] = TK.[Transaction Number] LEFT JOIN [Client] C 
ON T.[Client Number] = C.[Client Number] INNER JOIN [Transaction Type] TT ON T.[Transaction Type] = TT.[Type Code] 
 WHERE T.[Transaction Type]=9 AND T.[ExcludeFromBalances] = 0
 and t.[created Date]>=@StartDate and t.[created Date]<=@EndDate
and t.[Transaction Number] not in(select t.[Transaction Number] from VisitStatus vs inner join [Transaction] t on 
convert(datetime,convert(varchar,vs.Assign_Date,106))= convert(datetime,convert(varchar,t.[Transaction Date],106)) and Received_pay=[Transaction Amount]
and vs.[transaction number]=t.[Transaction Number]
where vs.[Transaction_type]=101 
and t.[Transaction Type] in(1,7,9,8,2)
and [created Date]>=@StartDate
and [created Date]<=@EndDate)
SELECT  @Pos=SUM(CASE WHEN [Transaction Type]=8 THEN [Transaction Amount] ELSE 0 END), @Poscount=count(*),
@PosTax=SUM(CASE WHEN [Transaction Type]=8 THEN [Transaction Tax] ELSE 0 END)
 FROM  
@tblTrans TK INNER JOIN [Transaction] T ON T.[Transaction Number] = TK.[Transaction Number] LEFT JOIN [Client] C 
ON T.[Client Number] = C.[Client Number] INNER JOIN [Transaction Type] TT ON T.[Transaction Type] = TT.[Type Code] 
 WHERE T.[Transaction Type]=8 AND T.[ExcludeFromBalances] = 0
 and t.[created Date]>=@StartDate and t.[created Date]<=@EndDate
and t.[Transaction Number] not in(select t.[Transaction Number] from VisitStatus vs inner join [Transaction] t on 
convert(datetime,convert(varchar,vs.Assign_Date,106))= convert(datetime,convert(varchar,t.[Transaction Date],106)) and Received_pay=[Transaction Amount]
and vs.[transaction number]=t.[Transaction Number]
where vs.[Transaction_type]=101 
and t.[Transaction Type] in(1,7,9,8,2)
and [created Date]>=@StartDate
and [created Date]<=@EndDate)
 DECLARE @CashDIRECTSALETAX NUMERIC(18,2)
 DECLARE @ChequeDIRECTSALETAX NUMERIC(18,2)
 DECLARE @CardDIRECTSALETAX NUMERIC(18,2)
 DECLARE @BankTransDIRECTSALE NUMERIC(18,2)
 DECLARE @BankTransDIRECTSALETAX NUMERIC(18,2)
 DECLARE @POSDIRECTSALETAX NUMERIC(18,2)
 SET @CashDIRECTSALETAX=0.00
 SET @ChequeDIRECTSALETAX=0.00
 SET @CardDIRECTSALETAX=0.00
 SET @BankTransDIRECTSALE=0.00
 SET @CashDIRECTSALETAX=0.00
 SET @BankTransDIRECTSALETAX=0.00
 select 
 @CashDIRECTSALE=ISNULL(sum(case when t.[Transaction Type]=1 then isnull(([Transaction Amount]),0) else 0 end),0),
 @CashDIRECTSALETAX=ISNULL(sum(case when t.[Transaction Type]=1 then isnull(([Transaction Tax]),0) else 0 end),0),
 @BankTransDIRECTSALE=ISNULL(sum(case when t.[Transaction Type]=2 then isnull(([Transaction Amount]),0) else 0 end),0),
 @BankTransDIRECTSALETAX=ISNULL(sum(case when t.[Transaction Type]=2 then isnull(([Transaction Tax]),0) else 0 end),0),
 @ChequeDIRECTSALE=ISNULL(sum(case when t.[Transaction Type]=7 then isnull(([Transaction Amount]),0) else 0 end),0),
 @ChequeDIRECTSALETAX=ISNULL(sum(case when t.[Transaction Type]=7 then isnull(([Transaction Tax]),0) else 0 end),0),
 @CardDIRECTSALE=ISNULL(sum(case when t.[Transaction Type]=9 then isnull(([Transaction Amount]),0) else 0 end),0),
 @CardDIRECTSALETAX=ISNULL(sum(case when t.[Transaction Type]=9 then isnull(([Transaction TAX]),0) else 0 end),0),
 --@CardDIRECTSALE=@CardDIRECTSALE+sum(case when t.[Transaction Type]=8 then isnull(([Transaction Amount]),0) else 0 end),
 --@CardDIRECTSALETAX=@CardDIRECTSALETAX+sum(case when t.[Transaction Type]=8 then isnull(([Transaction TAX]),0) else 0 end)
 @POSDIRECTSALE=ISNULL(sum(case when t.[Transaction Type]=8 then isnull(([Transaction Amount]),0) else 0 end),0),
 @POSDIRECTSALETAX=ISNULL(sum(case when t.[Transaction Type]=8 then isnull(([Transaction TAX]),0) else 0 end),0)
  from VisitStatus vs inner join [Transaction] t on  
  convert(datetime,convert(varchar,vs.Assign_Date,106))= convert(datetime,convert(varchar,t.[Transaction Date],106))
  and vs.[transaction number]=t.[Transaction Number]
 and Received_pay=[Transaction Amount]
where vs.[Transaction_type]=101 
and t.[Transaction Type] in(1,7,9,8,2)
and [created Date]>=@StartDate
and [created Date]<=@EndDate

select 
 @CashDIRECTSALE=ISNULL(@CashDIRECTSALE+ISNULL(sum(case when t.[Transaction Type]=1 then isnull(([Transaction Amount]),0) else 0 end),0),0),
 @CashDIRECTSALETAX=ISNULL(@CashDIRECTSALETAX+ISNULL(sum(case when t.[Transaction Type]=1 then isnull(([Transaction Tax]),0) else 0 end),0),0),
 @BankTransDIRECTSALE=ISNULL(@BankTransDIRECTSALE+ISNULL(sum(case when t.[Transaction Type]=2 then isnull(([Transaction Amount]),0) else 0 end),0),0),
 @BankTransDIRECTSALETAX=ISNULL(@BankTransDIRECTSALETAX+ISNULL(sum(case when t.[Transaction Type]=2 then isnull(([Transaction Tax]),0) else 0 end),0),0),
 @ChequeDIRECTSALE=ISNULL(@ChequeDIRECTSALE+ISNULL(sum(case when t.[Transaction Type]=7 then isnull(([Transaction Amount]),0) else 0 end),0),0),
 @ChequeDIRECTSALETAX=ISNULL(@ChequeDIRECTSALETAX+ISNULL(sum(case when t.[Transaction Type]=7 then isnull(([Transaction Tax]),0) else 0 end),0),0),
 @CardDIRECTSALE=ISNULL(@CardDIRECTSALE+ISNULL(sum(case when t.[Transaction Type]=9 then isnull(([Transaction Amount]),0) else 0 end),0),0),
 @CardDIRECTSALETAX=ISNULL(@CardDIRECTSALETAX+ISNULL(sum(case when t.[Transaction Type]=9 then isnull(([Transaction TAX]),0) else 0 end),0),0),
 --@CardDIRECTSALE=@CardDIRECTSALE+sum(case when t.[Transaction Type]=8 then isnull(([Transaction Amount]),0) else 0 end),
 --@CardDIRECTSALETAX=@CardDIRECTSALETAX+sum(case when t.[Transaction Type]=8 then isnull(([Transaction TAX]),0) else 0 end)
 @POSDIRECTSALE=ISNULL(@POSDIRECTSALE+ISNULL(sum(case when t.[Transaction Type]=8 then isnull(([Transaction Amount]),0) else 0 end),0),0),
 @POSDIRECTSALETAX=ISNULL(@POSDIRECTSALETAX+ISNULL(sum(case when t.[Transaction Type]=8 then isnull(([Transaction TAX]),0) else 0 end),0),0)
from [Transaction] t
where t.[Transaction Number] not in(
 select [Transaction Number]  from VisitStatus vs 
where Pay_Rec_Date>=@StartDate
and Pay_Rec_Date<=@EndDate and [Transaction Number] is Not null)
and t.[Transaction Type] in(1,7,9,8,2)
and t.[created Date]>=@StartDate
and t.[created Date]<=@EndDate
and t.[Client Number]='1005700'

 SELECT ISNULL(@Cash,0) AS CASH,ISNULL(@Cashcount,0) AS CASHCOUNT,ISNULL(@Cheque,0) AS CHEQUE,
 ISNULL(@Chequecount,0) AS CHEQUECOUNT,ISNULL(@Card,0)+ISNULL(@Pos,0) AS [CARD],
 ISNULL(@Cardcount,0)+ISNULL(@Poscount,0) AS CARDCOUNT,ISNULL(0,0) AS POS,ISNULL(0,0) AS POSCOUNT,
 isnull(@CashDIRECTSALE,0) AS CashDIRECTSALE,
 isnull(@ChequeDIRECTSALE,0) AS ChequeDIRECTSALE,
 isnull(@CardDIRECTSALE,0)+ISNULL(@POSDIRECTSALE,0) AS CardDIRECTSALE,
 isnull(0,0) AS posDIRECTSALE,
 isnull(@DIRECTCount,0) AS DIRECTCOUNT,
 ISNULL(@Cash,0)+ISNULL(@Cheque,0)+ISNULL(@Card,0)+ISNULL(@Pos,0)+ISNULL(@BankTrans,0) as TotalSale,
 ISNULL(@CashDIRECTSALE,0)+ISNULL(@ChequeDIRECTSALE,0)+ISNULL(@CardDIRECTSALE,0)+ISNULL(@POSDIRECTSALE,0)+ISNULL(@BankTransDIRECTSALE,0) as TotalDirectSale,
 ISNULL(@Cash,0)+ISNULL(@CashDIRECTSALE,0)+ISNULL(@Cheque,0)+ISNULL(@ChequeDIRECTSALE,0)+ISNULL(@Card,0)+ISNULL(@CardDIRECTSALE,0)+ISNULL(@Pos,0)+ISNULL(@POSDIRECTSALE,0)+ISNULL(@BankTransDIRECTSALE,0)+ISNULL(@BankTrans,0) as FinalTotalSale,
 ISNULL(@Cashcount,0)+ISNULL(@Chequecount,0)+ISNULL(@Cardcount,0)+ISNULL(@Poscount,0) as TotalCount,
 ISNULL(@CashDIRECTSALETAX,0) AS CashDIRECTSALETAX,
 ISNULL(@ChequeDIRECTSALETAX,0) AS ChequeDIRECTSALETAX,
 ISNULL(@CardDIRECTSALETAX,0)+ISNULL(@POSDIRECTSALETAX,0) AS CardDIRECTSALETAX,
 ISNULL(0,0) AS POSDIRECTSALE,
 ISNULL(@CashTAX,0) AS CashTAX,
 ISNULL(@CardTAX,0)+ISNULL(@PosTax,0) AS CardTAX,
 ISNULL(@BankTransDIRECTSALE,0) as BankTransDIRECTSALE,
 ISNULL(@BankTransDIRECTSALETAX,0) as BankTransDIRECTSALETAX,
 ISNULL(@BankTrans,0) as BankTrans,
 ISNULL(@BankTransTax,0) as BankTransTax
END
GO
