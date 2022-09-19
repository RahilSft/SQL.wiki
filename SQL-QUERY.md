USE [ELITESOFT]
GO
/****** Object:  StoredProcedure [dbo].[sp_ActivateNewSchedule]    Script Date: 19-09-2022 17:08:10 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
ALTER proc [dbo].[sp_ActivateNewSchedule]
As

Insert Into [Clipboard Type Records] ([Default]) Select [Default] from [Clipboard Type] Where [Type Code] = 36

declare @tmp varchar(max)
SET @tmp = ''
select @tmp = @tmp + [Default] + ',' from [Appointment_Clipboard_Schedule] Order By [Default] Asc

Update [Clipboard Type] Set [Default] = @tmp Where [Type Code] = 36

--Update [Clipboard Type] Set [Default] = (Select STRING_AGG(
--[Default]
--,',') from Appointment_Clipboard_Schedule
--Where [Type Code] = 36) Where [Type Code] = 36

