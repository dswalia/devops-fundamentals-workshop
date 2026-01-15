# Task for Exercise 2

1. Clone this repo and create your branch named ```exercise2_<your_name>```.

2. Create shell script with name ```main.sh``` in folder exercise2. This script should perform following tasks:
   - create folder ```sample```
   - make ```input.sh``` executable
   - execute ```input.sh``` and redirect it's output to ```/sample/output.txt```  

3. Commit and push your branch.

## Testing

```
diff -s -q /sample/output.txt expected.txt
```
