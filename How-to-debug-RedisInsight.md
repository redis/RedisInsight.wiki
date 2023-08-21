If you have any issues occurring in RedisInsight, you can follow the steps below to get more information about the errors and find their root cause.

## Connection issues

If you experience connection errors, try these steps.

### I. Launch RedisInsight in debug mode

Run the following command to launch RedisInsight in debug mode to get detailed logs:

1. Windows OS:

`cmd /C “set DEBUG=ioredis* && .\RedisInsight-v2.exe”`

2. MacOS (from the `/Applications` folder):

`DEBUG=ioredis* open RedisInsight-v2.app`

3. Linux OS:

`DEBUG=ioredis* redisinsight`

### II. Investigate logs

Open logs to investigate errors. Usually, they are located here:

`users/local_user/.redisinsight-v2`