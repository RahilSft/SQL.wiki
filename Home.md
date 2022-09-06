SELECT DISTINCT T.[Client Number] as Client_Number,[printed name] AS Name,
SUM(CASE WHEN TT.[Debit Credit Code]=1 THEN T.[Transaction Amount] ELSE T.[Transaction Amount]*-1 END) as CB, 
SUM(CASE WHEN TT.[Debit Credit Code]=1 THEN T.[Transaction Amount] ELSE 0 END) AS Invoices, 
SUM(CASE WHEN TT.[Debit Credit Code]=0 THEN T.[Transaction Amount] ELSE 0 END) AS Payments, 
SUM(CASE WHEN TT.[Debit Credit Code]=1 THEN 1 ELSE 0 END) as No_of_Invoice, 
SUM(CASE WHEN TT.[Debit Credit Code]=0 AND TT.[Client Accounting]<>0 THEN 1 ELSE 0 END)  as No_of_Payments,
SUM(CASE WHEN TT.[Debit Credit Code]=1 THEN T.[Transaction Amount] ELSE 0 END)-SUM(CASE WHEN TT.[Debit Credit Code]=0 THEN T.[Transaction Amount] ELSE 0 END) as Change
,Phone_Number as Mobile
-- INTO [ZT-Trans Sum Data-TZ-1556157953] 
FROM [Transaction] t LEFT JOIN [Client] c on  C.[Client Number] = T.[Client Number]
INNER JOIN [Transaction Type] TT ON T.[Transaction Type] = TT.[Type Code] 
inner join (select *  from (
select distinct [Client Number] as [Client_Number],[Phone Number] as Phone_Number,
ROW_NUMBER() over(partition by [Client Number] order by [Client Number]) as cou  from [Client Phone Numbers] where [Phone Name] in('Home','Mobile')
and len([phone number])>5) vv 
where cou=1) as temphone on temphone.[Client_Number]=C.[Client Number]
WHERE TT.[Client Accounting] <> 0 
AND CONVERT(datetime,convert(varchar,t.[Transaction Date],101))>=CONVERT(datetime,convert(varchar,@DateForm,101))
AND CONVERT(datetime,convert(varchar,t.[Transaction Date],101))<=CONVERT(datetime,convert(varchar,@DateTo ,101))
AND T.[ExcludeFromBalances] = 0 AND C.[Clinic Code] IN (1) 
GROUP BY T.[Client Number],[printed name],Phone_Number







Insert Into SmsTemplate (Lang,Clipboard,SMS) Values ('En',637,'Thanks for choosing elite vet, your appointment is confirmed with Dr. Maria Saliba on {datetime}')
Insert Into SmsTemplate (Lang,Clipboard,SMS) Values ('Ar',637,'شكرا لاختيار النخبة البيطرية ، تم تأكيد موعدك مع د. ماريا صليبا {datetime}')
Insert Into SmsTemplate (Lang,Clipboard,SMS) Values ('EnRe',637,'Thanks for choosing  Elite Veterinary, as a reminder of your appointment tomorrow with Dr. Maria Saliba - {datetime}')
Insert Into SmsTemplate (Lang,Clipboard,SMS) Values ('ArRe',637,'شكرا لاختيار النخبة البيطرية كتذكير لموعدك غدا مع د. ماريا صليبا -{datetime}')









