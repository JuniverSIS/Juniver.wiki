``` mssql
declare @startTime      datetime = DATEADD(MINUTE, 10, GETUTCDATE())
declare @announceTime   datetime = DATEADD(HOUR, -1, GETUTCDATE())
declare @registerTime   datetime = DATEADD(HOUR, -1, GETUTCDATE())
declare @seatingTime    time = '00:00:05'
declare @outTourneyId   int
declare @outReturnCode  int
set     @startTime      = DATEADD(MINUTE, 10, GETUTCDATE())
exec p_CreateTourney 61169, @startTime, @announceTime, @registerTime, @seatingTime, @outTourneyId out, @outReturnCode out
```