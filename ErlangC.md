# ErlangC Function

## Description
The `ErlangC` function calculates the probable amount of agents needed to meet the required service level and the probable service level for that number of agents in a record.

## Syntax
```powerquery
ErlangC(
  number_of_calls as number, 
  period_of_minutes as number, 
  average_handling_time as number, 
  required_service_level as number, 
  target_answer_time as number,
  maximum_occupancy as number, 
  shrinkage as number
) as record
```

## Parameters
- `number_of_calls` (number): The number of calls.
- `period_of_minutes` (number): The period of time in minutes.
- `average_handling_time` (number): The average handling time in seconds.
- `required_service_level` (number): The required service level as a decimal.
- `target_answer_time` (number): The target answer time in seconds.
- `maximum_occupancy` (number): The maximum occupancy as a decimal.
- `shrinkage` (number): The shrinkage as a decimal.

## Example
```powerquery
pqmath.ErlangC(100, 30, 180, 0.8, 20)
```

### Result
```powerquery
[Agents = 14, Service_Level = 0.888350019]
```

## Detailed Explanation
1. **Define Probability of Waiting Function**: 
   ```powerquery
   fnProbWait = (num_agents as number, traffic_intensity as number) =>
     let
       a_n = Number.Power(traffic_intensity, num_agents), 
       X = a_n / Number.Factorial(num_agents) * (num_agents / (num_agents - traffic_intensity)), 
       Y = List.Accumulate({0 .. (num_agents - 1)}, 0, (state, current) => state + Number.Power(traffic_intensity, current) / Number.Factorial(current)), 
       Pw = X / (Y + X)
     in
       Pw
   ```
   Calculates the probability of waiting for a given number of agents and traffic intensity.

2. **Define Service Level Function**: 
   ```powerquery
   fnServiceLevel = (num_agents as number, traffic_intensity as number, prob_waiting as number, tat as number, aht as number) =>
     let
       ServiceLevel = 1 - (prob_waiting * Number.Exp(- (num_agents - traffic_intensity) * (tat / aht)))
     in
       ServiceLevel
   ```
   Calculates the service level based on the number of agents, traffic intensity, probability of waiting, target answer time, and average handling time.

3. **Determine Calls per Hour**: 
   ```powerquery
   calls_per_hour = params{0} * 60 / params{1}
   ```
   Converts the number of calls to calls per hour.

4. **Determine Traffic Intensity (A)**: 
   ```powerquery
   A = calls_per_hour * params{2} / 3600
   ```
   Calculates the traffic intensity.

5. **Determine Initial Number of Agents (N)**: 
   ```powerquery
   N = A + 1
   ```
   Starts with the traffic intensity plus one as the initial number of agents.

6. **Calculate Probability of Waiting (Pw)**: 
   ```powerquery
   Pw = fnProbWait(N, A)
   ```
   Calculates the probability of waiting for the initial number of agents.

7. **Calculate Initial Service Level (SL)**: 
   ```powerquery
   SL = fnServiceLevel(N, A, Pw, params{4}, params{2})
   ```
   Calculates the initial service level.

8. **Iterate to Find Required Number of Agents**: 
   ```powerquery
   Iterate = List.Generate(
     () => [Agents = N, Service_Level = SL], 
     each [Service_Level] < params{3}, 
     each [
       Agents = [Agents] + 1, 
       Service_Level = fnServiceLevel([Agents] + 1, A, fnProbWait([Agents] + 1, A), params{4}, params{2})
     ]
   )
   ```
   Iterates to find the required number of agents to meet the required service level.

9. **Determine Final Number of Agents**: 
   ```powerquery
   Last = List.LastN(Iterate, 1){0}[Agents]
   ```
   Determines the final number of agents.

10. **Generate Output**: 
    ```powerquery
    Output = [
      Agents = Last + 1, 
      Service_Level = fnServiceLevel(Last + 1, A, fnProbWait(Last + 1, A), params{4}, params{2}),
      Occupancy = if A/(Last+1) > params{5} then A/(A/(Last+1)/100) else A/(Last+1),
      Shrinkage = (Last+1)/(1-(params{6}))
    ]
    ```
    Generates the output record with the final number of agents, service level, occupancy, and shrinkage.

## Metadata
- **Name**: ErlangC
- **Long Description**: This calculates the probable amount of agents needed to meet the required service level and the probable service level for that number of agents in a record.
- **Examples**: 
  - **Description**: This provides an answer for the following parameters: Number of Calls = 100; Period of Minutes = 30; Average Handling Time (Seconds) = 180; Required Service Level (% expressed as decimal) = .80; Target Answer Time (Seconds) = 20.
  - **Code**: `pqmath.ErlangC(100, 30, 180, 0.8, 20)`
  - **Result**: `[Agents = 14, Service_Level = 0.888350019]`