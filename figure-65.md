Else (
( [Dim Date].[Hierarchy Fiscal Year Semester
Quarter].CurrentMember,
[Measures].[Units Balance])
ParallelPeriod
(
[Dim Date].[Hierarchy Fiscal Year Semester Quarter].
[Fiscal Year],
1,
[Dim Date].[Hierarchy Fiscal Year Semester
Quarter).CurrentMember
),
[Measures].[Units Balance]
)
)
I
(
ParallelPeriod
(
[Dim Date].[Hierarchy Fiscal Year Semester Quarter].
[Fiscal Year],
1,
[Dim Date].[Hierarchy Fiscal Year Semester
Quarter]. CurrentMember
),
[Measures].[Units Balance]
)
End//
