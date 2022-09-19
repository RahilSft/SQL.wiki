CREATE TABLE [dbo].[Clipboard Type Records](
	[Id] [int] IDENTITY(1,1) NOT NULL,
	[Type Name] [nvarchar](50) NULL,
	[Default] [nvarchar](max) NULL,
	[Type Code] [nvarchar](50) NULL,
	[Record Date] [datetime] NULL,
PRIMARY KEY CLUSTERED 
(
	[Id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY] TEXTIMAGE_ON [PRIMARY]
GO

ALTER TABLE [dbo].[Clipboard Type Records] ADD  DEFAULT ('Appointment') FOR [Type Name]
GO

ALTER TABLE [dbo].[Clipboard Type Records] ADD  DEFAULT ((36)) FOR [Type Code]
GO

ALTER TABLE [dbo].[Clipboard Type Records] ADD  DEFAULT (getdate()) FOR [Record Date]
GO

