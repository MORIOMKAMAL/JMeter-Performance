# JMeter-Performance
WeatherAPI Performance Test using Apache JMeter
1. Objective

The goal of this project is to perform an end-to-end performance test on the WeatherAPI using Apache JMeter.
The test evaluates how the API behaves under different loads, focusing on:

1.Response time
2.Throughput
3.Error percentage

API stability under increased concurrency


2. Test Plan Design
Test Plan
 ├── User Defined Variables
 │      API_KEY = your_api_key_here
 │
 ├── Thread Group
 │      Number of Users: 10
 │      Ramp-Up Time: 5 seconds
 │      Loop Count: 5
 │
 ├── HTTP Request Defaults
 │      Protocol: https
 │      Server Name: api.weatherapi.com
 │
 ├── CSV Data Set Config (optional)
 │      File Name: cities.csv
 │      Variable Name: city
 │
 ├── HTTP Sampler 1: Current Weather API
 │      Method: GET
 │      Path: /v1/current.json
 │      Params:
 │         key = ${API_KEY}
 │         q   = ${city} (or fixed: London)
 │
 ├── HTTP Sampler 2: Forecast Weather API
 │      Method: GET
 │      Path: /v1/forecast.json
 │      Params:
 │         key = ${API_KEY}
 │         q   = ${city} (or fixed: Paris)
 │         days = 3
 │
 ├── Assertions
 │      Response Code = 200
 │      Response Contains: "location"
 │
 └── Listeners
         View Results Tree
         Summary Report
         Aggregate Report


3. Steps to Run the Test
3.1 GUI Mode
==>Open JMeter → Load WeatherAPI_Test.jmx
==>Add your WeatherAPI key under User Defined Variables → API_KEY
==>Add cities.csv if using parameterization

Run the test

Inspect:
-->View Results Tree
-->Summary Report
-->Aggregate Report
4. Key Observations
4.1 Load Scenario: 10 Users
---> Avg Response Time  = 143
--->Throughput = 8.2/sec
--->Error% = 0
--->Observation = WeatherAPI handles low load smoothly.

4.1 Load Scenario: 50 Users
---> Avg Response Time  = 127
--->Throughput = 30.3/sec
--->Error% = 0
--->Observation = Response time increases; API starts rate-limiting (HTTP 429).
4.3 API Behavior

Current Weather endpoint responds faster than Forecast API.

Forecast requests are heavier → higher latency.

WeatherAPI free tier applies rate limiting → errors appear at high concurrency.


| Metric            | 10 Users | 100 Users                                        |
| ----------------- | -------- | ------------------------------------------------ |
| Avg Response Time | 143 ms  | 130 ms                                   |
| Throughput        | 8.2/sec  | Increases initially → drops as throttling begins |
| Error Rate        | 0%       | 0%                      |

5.conclusion

Higher user load causes:

Increased latency

==>Reduced throughput after throttling
==>Spike in errors due to API rate limit
==>WeatherAPI performs well for normal loads but struggles under heavy concurrency in the free tier.
