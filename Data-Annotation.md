[DatabaseGenerated[DatabaseGeneratedOption.None]]//non auto increment property

public int ID

***


[Display(Name ="Realesed Date")]

[DataType(DataType.Date)]

[DisplayFormat(DataFormatString = "{0:yyyy-MM-dd}", ApplyFormatInEditMode = true)] //bring time that was edit with

public DateTime RealeseData { get; set; }

***
[Required]

[Display(Name = "Email")]

public string Email { get; set; }