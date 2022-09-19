USE [ELITESOFT]
GO
/****** Object:  StoredProcedure [dbo].[sp_InsertExistingAppointmentTime]    Script Date: 19-09-2022 17:09:45 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
ALTER proc  [dbo].[sp_InsertExistingAppointmentTime]
	as	
	IF NOT EXISTS(Select * from Appointment_Clipboard_Schedule Where [Type Code] = 36)
		BEGIN
			INSERT INTO Appointment_Clipboard_Schedule ([Default])
						EXEC [dbo].[SelectTimeSplit] 36 
		END
	ELSE
		BEGIN
			SELECT 1
		END