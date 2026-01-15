# Task for Exercise 4

1. Clone this repo and create your branch named ```exercise4_<your_name>```.

2. Create shell script with name ```main.sh``` in folder exercise4. This script should perform following tasks:
   - pull mysql latest image from docker hub
   - create container with name ```mydb``` port binding 4040 to 3306 and set environment variable ```MYSQL_ROOT_PASSWORD=admin```

3. Commit and push your branch.

## Testing

```
docker inspect mydb
```
