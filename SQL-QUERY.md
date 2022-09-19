USE [ELITESOFT]
GO

/****** Object:  Table [dbo].[Appointment_Clipboard_Schedule]    Script Date: 19-09-2022 16:49:00 ******/
SET ANSI_NULLS ON
GO

SET QUOTED_IDENTIFIER ON
GO

CREATE TABLE [dbo].[Appointment_Clipboard_Schedule](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Type Name] [nvarchar](50) NULL,
	[Default] [nvarchar](50) NULL,
	[Type Code] [nvarchar](50) NULL,
	[Inserted Date] [datetime] NULL,
PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO

ALTER TABLE [dbo].[Appointment_Clipboard_Schedule] ADD  DEFAULT ('Appointment') FOR [Type Name]
GO

ALTER TABLE [dbo].[Appointment_Clipboard_Schedule] ADD  DEFAULT ((36)) FOR [Type Code]
GO

ALTER TABLE [dbo].[Appointment_Clipboard_Schedule] ADD  DEFAULT (getdate()) FOR [Inserted Date]
GO


