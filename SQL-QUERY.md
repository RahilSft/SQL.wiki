USE [ELITESOFT]
GO
/****** Object:  StoredProcedure [dbo].[sp_ExistingAppointmentTime]    Script Date: 19-09-2022 17:16:29 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
ALTER proc  [dbo].[sp_ExistingAppointmentTime]
@time Varchar(5)
	as	
	IF EXISTS(Select * from Appointment_Clipboard_Schedule Where [Default] = @time)
		BEGIN
			SELECT Cast(1 as bit)
		END
	ELSE
		BEGIN
			SELECT Cast(0 as bit)
		END