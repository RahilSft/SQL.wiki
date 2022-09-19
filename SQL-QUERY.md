USE [ELITESOFT]
GO
/****** Object:  StoredProcedure [dbo].[AppointmentTimeSplit]    Script Date: 19-09-2022 17:11:25 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
ALTER proc  [dbo].[AppointmentTimeSplit]
as
Select Id,
[Default], 
--SUBSTRING([Default], 0, charindex(':', [Default], 0))
Case
When SUBSTRING([Default], 0, charindex(':', [Default], 0)) = '13' Then '01'
When SUBSTRING([Default], 0, charindex(':', [Default], 0)) = '14' Then '02'
When SUBSTRING([Default], 0, charindex(':', [Default], 0)) = '15' Then '03'
When SUBSTRING([Default], 0, charindex(':', [Default], 0)) = '16' Then '04'
When SUBSTRING([Default], 0, charindex(':', [Default], 0)) = '17' Then '05'
When SUBSTRING([Default], 0, charindex(':', [Default], 0)) = '18' Then '06'
When SUBSTRING([Default], 0, charindex(':', [Default], 0)) = '19' Then '07'
When SUBSTRING([Default], 0, charindex(':', [Default], 0)) = '20' Then '08'
When SUBSTRING([Default], 0, charindex(':', [Default], 0)) = '21' Then '09'
When SUBSTRING([Default], 0, charindex(':', [Default], 0)) = '22' Then '10'
When SUBSTRING([Default], 0, charindex(':', [Default], 0)) = '23' Then '11'
Else SUBSTRING([Default], 0, charindex(':', [Default], 0)) END
As HH,
RIGHT([Default],LEN([Default])-CHARINDEX(':',[Default])) As MM,
RIGHT(CONVERT(varchar(15),CAST([Default] AS TIME),100),2) As DN
from Appointment_Clipboard_Schedule Order By [Default]

