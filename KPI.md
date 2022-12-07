CASE
WHEN [Measures].[Units In] - [Measures].[Units Out] > 10
THEN 1
WHEN [Measures].[Units In] - [Meas ures].[Units Out] <=
10
AND
[Measures].[Units In] - [Measures].[Units Out ] >= 0
THEN 0
ELSE